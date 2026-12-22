# FindTheWayBot

FindTheWayBot is the crawler for a non-commercial search project centred on Buddhist teachings and texts, also covering related contemplative traditions—including yoga—and interdisciplinary work on meditation, mind, and reality.

Its purpose is to lead people directly to original teachings and work at their source. Every result links to the page of the teacher, author, translator, or publisher who offers it. The project does not reproduce what they offer, train AI on it, or compile its own encyclopedia of it. It exists to help teachers, authors, and those who share their work be found, and to help what they offer reach more people.

The search is in development. Results are intended to show a page's title, author, translator where supplied, source and licence, at most one short quoted line, and a link to the original page.

It identifies itself as: `FindTheWayBot (+https://github.com/wakingbuddhas/findTheWayBot)`

## How it behaves

- It reads `robots.txt` before fetching pages and respects its rules, including `Crawl-delay`.
- It makes at most one request per second to each site, and waits longer when the site asks.
- It fetches public pages only: nothing behind a login or a paywall.
- It respects `noindex`, `nosnippet`, and `max-snippet` instructions in pages and `X-Robots-Tag` headers.
- Saved copies are used to build the search index. They are not republished or sold.
- Collected pages are never used to train AI models.

## To keep it out

Add this to your site's `robots.txt`:

```text
User-agent: FindTheWayBot
Disallow: /
```

## To request removal or report a problem

[Open an issue](https://github.com/wakingbuddhas/findTheWayBot/issues/new) or email [wakingbuddhas@proton.me](mailto:wakingbuddhas@proton.me). Please include the affected page or site address.
