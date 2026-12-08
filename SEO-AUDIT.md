# SEO Audit — Pre-implementation

Audited: 8 December 2026. Scope: all 17 HTML documents, shared JavaScript/CSS, sitemap and robots file.

## Findings before changes

- All 17 HTML pages had the same generic title and description, and every canonical pointed to the homepage.
- HTML document bodies were empty apart from a noscript message; the visible page headings and content were inserted only by JavaScript. Thus source HTML had no H1, substantive content or crawlable internal navigation.
- A generic `CleaningService` JSON-LD object was duplicated on every page, with incomplete contact information and no page-specific WebPage, Service or breadcrumb entities.
- Sitemap contained all 17 URLs but had no `lastmod` values. Robots rules allowed all paths and referenced the sitemap.
- Images were externally hosted Unsplash assets; several `alt` values described the service or an idealized scene rather than known image details. Dimensions were not specified in generated markup.
- The shared header, footer, contact page, schema and quote email target used the telephone number for WhatsApp. Required WhatsApp number supplied in the SEO brief was absent.
- UTF-8 charset declarations existed, but navigation symbols and copyright symbols in the JavaScript source had degraded to question marks.
- Local static file references were checked: none were missing. Page-specific metadata and visible source content were otherwise absent.

## Limits

This repository contains no hosting configuration or server logs. HTTPS availability, www redirects, response codes, redirect chains, production asset delivery, real image content, Google indexing, Lighthouse/PageSpeed and live structured-data results cannot be verified from the local files alone.
