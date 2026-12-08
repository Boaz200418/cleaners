# Redemption Cleaners SEO Implementation Report

Completed: 8 December 2026. This report summarizes the local repository audit and changes. It does not claim the website is deployed, indexed, or visible in Google Search.

## Page-by-page metadata

Every HTML page now has a unique title, description, canonical URL, Open Graph title/description/URL/image, a UTF-8 declaration, and one static H1 in the HTML source. The primary page content remains progressively enhanced by the existing JavaScript renderer.

| Page | SEO title | Meta description |
|---|---|---|
| `about.html` | About Redemption Cleaners | Cape Town Cleaning Team | Learn about Redemption Cleaners, a residential and commercial cleaning brand operated by ONE OF THEM GROUP (Pty) Ltd in Cape Town. |
| `carpet-cleaning.html` | Carpet Cleaning Cape Town | Redemption Cleaners | Ask for a Cape Town carpet cleaning quote, including deep cleaning and suitable spot treatment for residential and commercial carpets. |
| `cleaning-and-detailing.html` | Cleaning & Detailing Cape Town | Redemption Cleaners | Enquire about detailed cleaning in Cape Town, with careful attention to fixtures, surfaces and overlooked areas throughout your property. |
| `cleaning-services.html` | Residential & Specialist Cleaning Services | Redemption Cleaners | Browse home, office and specialist cleaning services in Cape Town, from deep cleaning to carpets, floors and windows. |
| `commercial-cleaning.html` | Commercial & Office Cleaning Cape Town | Redemption | Enquire about commercial and office cleaning in Cape Town, including floor, carpet, window and move cleaning. Once-off and recurring requests welcome. |
| `contact.html` | Contact Redemption Cleaners | Cape Town | Contact Redemption Cleaners in Cape Town by phone or WhatsApp to discuss residential and commercial cleaning requirements. |
| `deep-cleaning.html` | Deep Cleaning Services Cape Town | Redemption Cleaners | Request a Cape Town deep cleaning quote for kitchens, bathrooms, built-up grime, fixtures and hard-to-reach areas. Residential and commercial enquiries. |
| `floor-scrubbing.html` | Floor Scrubbing Services Cape Town | Redemption | Request a quote for suitable hard-floor scrubbing in Cape Town. Methods are selected to suit the floor type and property requirements. |
| `high-level-cleaning.html` | High-Level Cleaning Cape Town | Redemption Cleaners | Enquire about accessible high-level cleaning in Cape Town. Elevated work depends on site assessment, safe access and suitable equipment. |
| `index.html` | Cleaning Services Cape Town | Redemption Cleaners | Residential and commercial cleaning services in Cape Town. Request a tailored quote for home cleaning, offices, carpets, windows and more. |
| `move-in-move-out-cleaning.html` | Move-In & Move-Out Cleaning Cape Town | Redemption | Prepare a Cape Town property for occupation or handover with move-in and move-out cleaning. Request a tailored quotation. |
| `privacy.html` | Privacy Policy | Redemption Cleaners | Read how Redemption Cleaners handles information you provide through telephone, WhatsApp and email enquiries. |
| `quote.html` | Request a Cleaning Quote Cape Town | Redemption Cleaners | Request a tailored residential or commercial cleaning quotation in Cape Town. Share your property type, location, service needs and preferred timing. |
| `residential-cleaning.html` | Residential Cleaning Cape Town | Redemption Cleaners | Enquire about house cleaning in Cape Town, from detailed home cleaning to carpets, windows and move preparation. Tailored quotations available. |
| `terms.html` | Terms and Conditions | Redemption Cleaners | Review the terms for using the Redemption Cleaners website, requesting quotations and confirming cleaning bookings. |
| `underneath-cleaning.html` | Underneath Cleaning Cape Town | Redemption Cleaners | Ask about cleaning beneath accessible furniture and appliances in Cape Town. Access and furniture-moving limits are discussed before quoting. |
| `window-cleaning.html` | Window Cleaning Cape Town | Redemption Cleaners | Enquire about residential and commercial window cleaning in Cape Town, including accessible glass, frames and tracks. |

## Keyword mapping

| Page | Main search intent |
|---|---|
| `index.html` | Cleaning services Cape Town; residential and commercial cleaners |
| `residential-cleaning.html` | House cleaning and residential cleaners Cape Town |
| `commercial-cleaning.html` | Commercial and office cleaning Cape Town |
| `deep-cleaning.html` | Deep cleaning services Cape Town |
| `cleaning-and-detailing.html` | Detailed cleaning services Cape Town |
| `underneath-cleaning.html` | Underneath cleaning and accessible hidden areas |
| `floor-scrubbing.html` | Floor scrubbing and hard-floor cleaning Cape Town |
| `high-level-cleaning.html` | High-level cleaning Cape Town; safe access limitations stated |
| `carpet-cleaning.html` | Carpet cleaning and carpet deep cleaning Cape Town |
| `window-cleaning.html` | Residential and commercial window cleaning Cape Town |
| `move-in-move-out-cleaning.html` | Move-in, move-out and handover cleaning Cape Town |
| `cleaning-services.html` | Residential, office and specialist services |
| `quote.html` | Cleaning quote and quotation requests Cape Town |
| `contact.html` | Contact and business enquiries |
| `about.html` | Business and brand identity |
| `privacy.html`, `terms.html` | Legal and trust information |

Keywords are used in page titles, descriptions and page copy where they describe the actual enquiry. No suburb pages, address, reviews, ratings, credentials or opening hours were invented.

## Technical changes

- Replaced duplicate metadata and homepage-only canonicals with unique metadata and a self-referencing HTTPS canonical on every page.
- Added static HTML fallbacks with a page-specific H1 and summary, crawlable site navigation and contact links. Existing JavaScript enhancement and responsive styling remain in place.
- Added shared JSON-LD `Organization`, `WebSite` and page-specific `WebPage` entities; service pages also describe the relevant `Service` and non-home pages include `BreadcrumbList`. No address, coordinates, rating or hours are present.
- Kept Cape Town as the only structured-data service area represented. This is based on the supplied business brief; no surrounding suburb claims were added.
- Updated the sitemap to include all 17 canonical pages with `lastmod` 2026-12-08. `robots.txt` allows crawling and references that sitemap.
- Separated calls (`tel:+27601110724`) from WhatsApp (`https://wa.me/27646887911`) across the shared site interface, quote actions, schema and static fallback.
- Removed visibly degraded question-mark glyphs from navigation/footer controls. HTML is UTF-8.
- Existing image URLs use Unsplash's automatic format and image sizing parameters. The renderer sets image dimensions and lazy loading for generated content; hero images remain CSS backgrounds.

## Automated checks

| Check | Result |
|---|---|
| HTML pages enumerated | 17 |
| Unique title and description per page | Pass (17 each) |
| Static H1 and self-canonical per page | Pass (17 each) |
| JSON-LD parsed as JSON | Pass (17 pages) |
| Schema types present | `Organization`, `WebSite`, `WebPage`, `Service`, `BreadcrumbList` |
| Sitemap XML parse | Pass (17 URLs, each has `lastmod`) |
| Robots sitemap reference | Pass |
| Missing local HTML/CSS/JS references | None found |
| JavaScript syntax (`node --check`) | Pass |
| UTF-8 declarations / replacement characters | Pass / none detected |
| Telephone and WhatsApp numbers in code | Pass; separate numbers are present |

## Not verified locally

No browser automation, Lighthouse, PageSpeed Insights, deployed HTTP checks or Google validation tools were available/used for this audit. Image availability, visual mobile rendering, keyboard behavior, horizontal overflow, Core Web Vitals, TLS, www-to-apex redirects, HTTP status, redirect chains and live JSON-LD results require a deployed URL and browser or remote inspection. The repository does not include hosting rules to enforce a www redirect. Domain-level HTTPS/host canonical behavior must be configured at the host/CDN.

## Google Search Console setup

1. Open Google Search Console and add a **Domain** property for `redemptioncleaners.co.za`.
2. Verify the domain by adding the TXT record Google provides at the DNS provider. DNS was not changed by this work.
3. After the site is served over HTTPS at the preferred apex domain, open **Sitemaps** and submit `https://redemptioncleaners.co.za/sitemap.xml`.
4. Use **URL Inspection** for the homepage, each key service page, and quote/contact pages. Confirm Google's selected canonical matches the declared canonical, then request indexing where appropriate.
5. Review **Pages / Indexing**, sitemap processing, Core Web Vitals and Search results performance regularly. Search Console reports should be treated as the evidence for indexing and search impressions; this local audit makes no indexing claim.
