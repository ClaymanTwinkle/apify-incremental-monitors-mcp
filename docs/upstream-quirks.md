# Upstream Scraping & Monitoring Quirks (Production Notes)

Reusable engineering notes and snippets collected while building 19 lightweight Node.js monitoring Actors (all running on 256–512 MB containers with zero headless browser).

---

## 1. SEC EDGAR EFTS: `dateRange=custom` Silently Ignores `startdt` Without `enddt`

When querying SEC's Full-Text Search endpoint (`https://efts.sec.gov/LATEST/search-index`), passing `dateRange=custom&startdt=2026-12-01` **without `enddt`** causes EFTS to silently ignore the date filter and return historical filings from years ago.

Always populate **both** bounds (defaulting `enddt` to today's UTC date and `startdt` to an explicit floor when only one bound is supplied):

```ts
export function buildEftsDateParams(sinceDate?: string, untilDate?: string): URLSearchParams {
  const params = new URLSearchParams();
  if (sinceDate || untilDate) {
    params.set('dateRange', 'custom');
    params.set('startdt', sinceDate || '2001-01-01');
    params.set('enddt', untilDate || new Date().toISOString().slice(0, 10));
  }
  return params;
}
```

For **Form 4 insider alerts**, ~80% of raw filings are RSU grants, tax withholdings, or option exercises rather than active conviction buys. Parse the underlying Form 4 ownership XML and filter strictly to non-derivative `<transactionCode>P</transactionCode>` (open-market purchase) with a minimum notional USD threshold, deduplicating on `accessionNumber` rather than timestamps.

---

## 2. Google Patents: Nested US Claim 1 Truncation & Citation Caps

Google Patents serves structured search JSON from `/xhr/query` (up to 100 hits per page via `num=100`) and semantic HTML at `/patent/{PUBLICATION_NUMBER}/en`. Three common parser pitfalls:

1. **Nested `<div class="claim-text">` in US patents:** Selecting only the first `.claim-text` node truncates US Independent Claim 1 at the first subparagraph. Instead, extract the entire `section[itemprop="claims"]` block and slice from Claim 1 up to the Claim 2 boundary (`num="2"` / `id="CLM-00002"` / `\n2. `) — this works consistently across **US, EP, and WO** formats.
2. **Citation counts silently capped at 100:** Count all unique publication numbers in the backward/forward citation tables (`tr[itemprop="backwardReferencesOrig"]`, `tr[itemprop="forwardReferencesOrig"]`) *before* slicing sample arrays to 100.
3. **Family member double-counting:** Match `<(li|tr)[^>]*itemprop="application">` rather than `[itemprop="application"]` globally to avoid counting an outer `<section>` wrapper as an extra family member.

---

## 3. Apple Podcasts RSS: Proxy Email Aliases & 5 MB XML Feeds

About 60–70% of podcasts expose `<itunes:owner><itunes:email>`, but ~20–25% of those are hosting-platform forwarding aliases (`podcasts+...@anchor.fm`, `info+...@mg-eu.acast.com`, `...@feeds.transistor.fm`) that pass MX verification while hurting cold-email deliverability.

```ts
const PROXY_EMAIL_DOMAINS = new Set([
  'anchor.fm', 'spotify.com', 'acast.com', 'rss.com',
  'podbean.com', 'buzzsprout.com', 'spreaker.com',
  'transistor.fm', 'captivate.fm', 'redcircle.com',
  'megaphone.fm', 'art19.com', 'simplecast.com',
]);

export function isPlatformProxyEmail(email: string): boolean {
  const lower = email.toLowerCase().trim();
  const at = lower.lastIndexOf('@');
  if (at === -1) return false;
  const local = lower.slice(0, at);
  const domain = lower.slice(at + 1);
  if (PROXY_EMAIL_DOMAINS.has(domain)) return true;
  for (const host of PROXY_EMAIL_DOMAINS) {
    if (domain.endsWith(`.${host}`)) return true;
  }
  return /^(noreply|no-reply|donotreply|support|privacy|podcasts\+)/i.test(local);
}
```

To avoid blowing memory on 4–6 MB daily-show feeds, stream the response via `ReadableStream.getReader()` and call `AbortController.abort()` once you've closed enough `</item>` tags (or hit ~512 KB). This keeps peak RAM under ~46 MB even on 1,000-episode feeds.

---

## 4. GitHub Releases Without the 60 req/hr REST Rate Limit

Unauthenticated REST calls to `api.github.com/repos/{owner}/{repo}/releases` exhaust the 60 req/hr IP quota quickly. Instead:

- Poll the public Atom feed at `https://github.com/{owner}/{repo}/releases.atom` — zero token needed and includes full release notes HTML.
- When skipping prereleases (`-canary`, `-rc`, `-beta`, `-alpha`), test **`tagName` only**, not the release title (otherwise titles mentioning `"canary"` or `"beta"` in prose cause false skips).
- When stripping HTML tags from release notes, strip HTML tags *before* decoding HTML entities (and decode `&amp;` last) so generics like `Array<string>` and `<Button>` survive intact instead of being stripped as unknown HTML tags.

---

## 5. App Store Reviews: Silent Empty RSS Feeds

Apple's public iTunes RSS feed (`itunes.apple.com/{cc}/rss/customerreviews/...`) stops at 500 reviews per country and occasionally returns an empty feed (`entry: undefined`) with HTTP 200. Treating an empty response as "0 new reviews" silently blinds monitoring pipelines — always emit an explicit run `summary` row recording the coverage source/status and retry empty responses with a cache-busting parameter before concluding no reviews exist.
