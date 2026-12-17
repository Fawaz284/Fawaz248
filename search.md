[← Fawaz Fadel](./README.md)

# Why were pages missing from my search results?

I built a search engine at Carleton University that crawled **1,000 pages** and served ranked results through an HTTP API. When some pages failed to show up in searches, the first thing I needed to know was whether the search engine could see them at all.

## Where a page could disappear

| Stage | What happens | What I wanted to know |
| --- | --- | --- |
| Crawl | A Node.js crawler follows links and parses pages. | Did the crawler accept the URL? |
| Index | MongoDB stores the pages for retrieval. | Did the page reach the index? |
| Rank | The search service combines text relevance with link importance. | How far down the results did the page appear? |

The missing pages never reached MongoDB. My crawler’s URL filter was rejecting valid links. I fixed the filter and checked the crawl logs against the index to confirm that **all 1,000 pages** were present.

## How I ranked the pages

I used two signals to answer different questions.

- **TF-IDF** measures how closely a page matches the query. A word carries more weight when it appears often on a page but rarely across the collection.
- **PageRank** uses the links between pages. A link from an important page can carry more weight, especially when that page links to few others.

For example, imagine searching a university website for *compiler design*. A course outline might match both words closely, while the department homepage has far more links pointing to it. The two scores capture those different strengths. I combined them to order the results and served the search API on OpenStack.

## What I’d test next

I’d use a small, local set of pages that includes a valid link the old filter rejected and a link that should stay outside the crawl. The regression test should fail with the original filter, pass with the fix and confirm that the second link still stays out of the index.

The lesson I took from this bug was simple. Before changing the ranking algorithm, check which pages it gets to rank.
