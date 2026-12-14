# Review: paperboy-web-spec.md, second revision (2026-12-08)

The revised spec (`specs/paperboy-web-spec.md`) checked against Paperboy and the conventions of SEN, with its web services and the Wayback calls tried on *An Alien Mind*.
Phase 1 (cited and linked addresses, reading a page on *Enrich*, *Find source* in Shoji) is committed.

## Decision (user, 2026-12-08)

Context.dev and Marginalia are added, each switched on by the user's own key, to be tried for usefulness; *Enrich* searches by itself and *Find source* is only the fallback. Nothing else
of the spec before 1.0. Built as in section 2, with one difference: a single page with the cited title that names the author is taken without asking.

## Verdict

The revision drops public SearXNG, which is right, and the Wayback ideas are useful in a narrower form. The new keyless sources are weaker than the table says. The parts that decide
whether a hit is the right one (scoring) and where it is stored were not revised.

## 1. Lookup sources

| Source | Tried | Verdict |
| --- | --- | --- |
| Context.dev | Works without a key. The essay came **third**, after two unrelated arXiv papers; a wiki page with the same title and commentary followed. | Possible as an **opt-in** only. Its [terms](https://www.context.dev/terms) allow using queries and results to train models unless a request uses zero data retention; keyless [limits can change](https://docs.context.dev/keyless.md). Whether zero data retention works without a key was not checked. |
| DuckDuckGo HTML | Not queried | **Drop.** It is the page for people, not an API. I read the [acceptable use policy](https://duckduckgo.com/acceptable-use) ("similarly display any portion of the services within another service") as against showing its hits in Paperboy. The advice on pacing is about staying below its bot detection. |
| Marginalia | `API-Key: public` answered *Daily Limit Exceeded* to the first request | At most with the user's own key: free [by e-mail, non-commercial, results CC-BY-NC-SA](https://about.marginalia-search.com/article/api/). The spec itself says it does not index sites like openai.com. |
| Serper | [Pricing page](https://serper.dev/) offers 2,500 free queries | Fine as a user's own key. A one-time allowance, not a monthly one. |
| Exa, Tavily | Not tried | As before: the user's own key. |
| Rogue Scholar | (first review) | Unchanged mistake: `links.self_html` is its own record page, the original address is in `metadata.identifiers`. |

**Order.** A waterfall over several third parties sends the title to one more company with every miss. Better: the address of the citation or PDF; Rogue Scholar; then **the one search
provider the user chose** (own SearXNG or own key), else *Find source* in the browser. No provider on by default.

## 2. Ranking of search hits

The scoring section is the old one (and still names `min_match_score`, which left the configuration): a first passing hit wins, and an exact title alone is rejected. Instead:

1. Take the hits of the one provider; do not stop at the first.
2. **Title is a gate, not a score:** the title without the site name equals the cited title. On the test this removes both arXiv papers and the longer commentary titles.
3. Order what is left: host named by the citation; page declares the cited author; **first Wayback capture** in or after the cited month, earlier first, never archived last.
4. Show them in Paperboy's chooser. The user picks; nothing is taken automatically.

The Wayback order worked on the test (first captures, [CDX API](https://web.archive.org/cdx/search/cdx), about 1 s each):

| Hit | First capture |
| --- | --- |
| openai.com (the original) | 6 Sep 2026, 17:16 |
| unite.ai (commentary) | 7 Sep 2026, 07:16 |
| thezvi.substack.com (commentary) | 7 Sep 2026, 19:38 |
| aiwiki.ai, Spotify, aitoolsreview.co.uk | none |

It is one case: a hint for ordering, not a proof of origin.

## 3. Dates

* **The explanation of Citoid's wrong date is not right.** The page has no `datePublished` or `article:published_time` at all. It does have `<time>` elements for **related articles**,
  the first one 3 December 2026: that is the date Citoid took. A rule about `dateModified` would not have helped. Leave Citoid out.
* **A first capture is an upper bound, not the publication date.** An address can be older than its present content. Use it to reject a page date that is later; do not write it as `dc:date`.
* The date of the citation stays what it is (the page only fills what is missing), so for cited works the check rarely matters.
* The two statements of the rule in the spec differ (use the cited year if it matches / accept only if it matches).

## 4. Archive link

The `available` call without a date returned the **newest** snapshot (today's). With `&timestamp=<cited date>` it returned the one of 6 September, which is what the author cited. Ask with the date.

## 5. Still open from the first review

* Stage 1 has no sections for the new providers, and `providers` does not list `serper`.
* Stage 3 is unchanged: use `schema:url`, `schema:archivedAt`, `dc:identifier`, `dc:title`, `dc:creator`, `dc:publisher`, `dc:date`, and the Reference entity (no `web-article`, no new `SEN:` names).
* Configuration belongs in `settings/sen/paperboy.settings` and the settings window.
* Nothing on the web while the server waits for citations; searching only on request.

## 6. Plan

**Phase 2, small, no key (after 1.0):** on *Enrich*, ask for the snapshot near the cited date, write `schema:archivedAt`, read the snapshot if the page is gone. A setting, off by default,
a slot in `sen-papers.yaml` and a field in Shoji.

**Phase 3, only if *Find source* proves too tedious:** one search provider of the user's choice, ranked as in section 2, for one Reference on request.
