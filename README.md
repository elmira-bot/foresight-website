# Foresight Insurance Group website

One-page website for Foresight Insurance Group, an insurance agency for trucking businesses.

The whole site is one file: `index.html`. There is no build step.

## Updating business details

Open `index.html` and find `const SETTINGS` near the top of the `<script>` block. Fill in:

- `phone`, `claimsPhone`, `email`
- `address`, `hours`
- `licenses` and `insurers`
- `quoteTurnaround`
- `formEndpoint` (the URL of a form service that accepts a JSON POST)

Anything left empty stays hidden on the page. The "Opening soon" banner shows until a phone or email is set. While `formEndpoint` is empty, the request form shows a summary and sends nothing.

## Search engines

- `robots.txt` lets search engines read the whole site and points them to the sitemap.
- `sitemap.xml` lists the site's pages. When a page is added, add its address here.
- The `google-site-verification` tag in the `<head>` of `index.html` keeps the site verified in Google Search Console, under the office@ Google account. Do not remove it.
- The page builds its schema.org business data (`InsuranceAgency`) from `SETTINGS`: name, email, phone and address. Write the address as `street, city, ST 00000`.

## Hosting

Served with GitHub Pages from the `main` branch, root folder.
