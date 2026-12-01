---
title: ArchdevCrawler
---

# ArchdevCrawler

ArchdevCrawler is a small web crawler. It fetches public web pages, mostly product pages of online shops, only when an
authorised service asks for them: a single page or a limited crawl of one site. It does not crawl the web on its own
and does not build a search index.

## What it does

- Fetches only public pages. It does not log in, fill in forms, buy anything or solve CAPTCHAs.
- Reads `robots.txt` before it fetches a page from a site, and does not fetch pages that `robots.txt` disallows for it.
- Sends one request at a time to a site, with a pause between requests, and limits how many pages it fetches from one
  site per day. These limits apply to all of its traffic together.
- When a site answers 401, 403 or 429, or shows a verification page, it stops that request or crawl for the site.
  It does not try to get around
  bot protection, does not pretend to be a person's browser and does not hide its name.
- When a page needs JavaScript, it loads it in a headless browser whose User-Agent still carries the ArchdevCrawler
  name.

## How it identifies itself

Product token (the name to use in `robots.txt`): `ArchdevCrawler`

Full User-Agent:

```text
Mozilla/5.0 (compatible; ArchdevCrawler/<version>; +https://archdev-arciszewski.github.io/ArchdevCrawler/)
```

When a page is loaded in the headless browser, the browser's own User-Agent ends with:

```text
ArchdevCrawler/<version> (+https://archdev-arciszewski.github.io/ArchdevCrawler/)
```

`<version>` is the version of the running service. Rules in `robots.txt` match the name `ArchdevCrawler` without a
version.

## How to block it or limit it

Add a group for `ArchdevCrawler` to your `robots.txt`. To block the whole site:

```text
User-agent: ArchdevCrawler
Disallow: /
```

To block only a part of the site:

```text
User-agent: ArchdevCrawler
Disallow: /checkout/
Disallow: /account/
```

The crawler caches `robots.txt` for a while, so a change may take some time to apply.

## How to verify it

We do not publish a list of IP addresses. Anyone can copy a User-Agent, so the name alone does not prove that a
request came from us. A request that does not carry the User-Agent above is not from
ArchdevCrawler. If you are not sure whether a request came from us, block the token in `robots.txt` or open an issue.

## Contact and problems

Please open an issue in this repository: https://github.com/archdev-arciszewski/ArchdevCrawler/issues. Describe the site and the problem, for example too many
requests or pages that should not be fetched. Do not put personal data or passwords in an issue: issues are public.

---

## Po polsku (skrót)

ArchdevCrawler to mały robot internetowy. Pobiera publiczne strony, głównie strony produktów sklepów internetowych, na
żądanie uprawnionej usługi: jedną stronę albo ograniczone przejście po jednej witrynie; sam nie przeszukuje sieci.
Przestrzega `robots.txt`, wysyła do jednej witryny jedno zapytanie naraz z przerwą i ma dzienny limit stron na
witrynę. Nie loguje się, nie omija zabezpieczeń przed botami i przerywa dane żądanie albo przejście po witrynie przy
odpowiedzi 401, 403, 429 albo stronie weryfikacji.

Nazwa do `robots.txt`: `ArchdevCrawler`. Pełny User-Agent:
`Mozilla/5.0 (compatible; ArchdevCrawler/<version>; +https://archdev-arciszewski.github.io/ArchdevCrawler/)`, gdzie `<version>` to wersja działającej usługi.
Reguły w `robots.txt` dopasowują nazwę `ArchdevCrawler` bez wersji.

Blokada całej witryny:

```text
User-agent: ArchdevCrawler
Disallow: /
```

Nie publikujemy listy adresów IP. Kontakt i zgłoszenia: zgłoszenie (issue) w tym repozytorium, https://github.com/archdev-arciszewski/ArchdevCrawler/issues.
Zgłoszenia są publiczne, więc nie wpisuj w nich danych osobowych ani haseł.
