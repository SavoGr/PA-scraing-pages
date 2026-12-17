# Business Requirements Document: PA Scraper

## 1. Purpose

Automatically collect used car listings from polovniautomobili.com that match user-defined filters, store them in a GitHub repository, and publish them on a GitHub Pages website.

## 2. Scope

- In scope: Playwright scraper, filter config file, listing database in the repo, image download, daily GitHub Actions run, static HTML page on GitHub Pages.
- Out of scope: external servers, paid hosting, manual or agent involvement after setup.

## 3. Stakeholders

- Owner and end user: savo (SavoGr)

## 4. Functional Requirements

| ID | Requirement |
|----|-------------|
| FR-1 | Search filters are defined in one config file (`config.json`). |
| FR-2 | Supported filters: brand, model, year from/to, price from/to, fuel, power from/to (HP), mileage from/to, tag. |
| FR-3 | Multiple searches can be defined in the config. |
| FR-4 | The scraper navigates polovniautomobili.com with Playwright and applies the filters. |
| FR-5 | For each listing not already in the database, store its basic data and 2 images. |
| FR-6 | Listings already stored are skipped. |
| FR-7 | The scraper runs automatically once a day via GitHub Actions, and can also be run manually. |
| FR-8 | Results (database, images) are committed back to the repository. |
| FR-9 | An HTML page is generated showing all listings ever collected, with basic data, images and a link to the original listing. |
| FR-10 | The page is hosted on GitHub Pages. |

## 5. Non-Functional Requirements

- NFR-1: Fully automatic, no manual or agent action after initial setup.
- NFR-2: Everything hosted on GitHub (code, data, images, website).
- NFR-3: All code, config, documentation and the generated page are in English.
- NFR-4: Filters can be changed by editing `config.json` directly on GitHub.

## 6. Data Stored per Listing

- Listing ID, title, URL
- Brand, model, year, price
- Fuel, power (HP), mileage
- 2 images
- Date first seen

## 7. Assumptions and Constraints

- GitHub Actions needs "Read and write" workflow permissions.
- GitHub Pages on a private repo requires GitHub Pro; otherwise the repo must be public.
- Site structure may change and break the scraper.

## 8. Acceptance Criteria

- A daily run adds only new listings matching the config.
- The Pages site shows all collected listings with data, images and links.
- No manual steps are needed after initial setup.
