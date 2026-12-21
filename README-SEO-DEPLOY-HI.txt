# Nirvix Ai – SEO update package

## What changed
- Existing app HTML was preserved, with only SEO metadata / JSON-LD appended inside `<head>`.
- Existing server routes and app logic were retained; small explicit GET routes were added for robots.txt, sitemap.xml, Founder page, Google verification file and two SEO images.
- Added `/founder` public profile page for Er. Ranjan Kumar.
- Added `robots.txt`, `sitemap.xml`, and `seo-assets/`.
- The uploaded Google HTML verification file is served at `/googledaef11f3c585aa0b.html` with its original verification text.
- The meta verification token supplied in chat was also added to the home page and Founder page.

## Deploy safely
1. Keep a backup of the currently deployed project and database settings.
2. Extract this ZIP. Upload/replace the project files in the same Render service/root directory used by the current app. Keep the existing Render environment variables and database configuration unchanged.
3. Do not delete the existing database or change the Render start command (`npm start`).
4. Deploy and test these URLs:
   - https://nirvix-ai-wrhs.onrender.com/
   - https://nirvix-ai-wrhs.onrender.com/founder
   - https://nirvix-ai-wrhs.onrender.com/robots.txt
   - https://nirvix-ai-wrhs.onrender.com/sitemap.xml
   - https://nirvix-ai-wrhs.onrender.com/googledaef11f3c585aa0b.html
   - https://nirvix-ai-wrhs.onrender.com/seo-assets/nirvix-ai-logo.png
   - https://nirvix-ai-wrhs.onrender.com/seo-assets/er-ranjan-kumar.jpg
5. In Google Search Console, add the URL-prefix property `https://nirvix-ai-wrhs.onrender.com/`. Use HTML tag verification (the supplied meta token) or HTML file verification (the uploaded exact filename). Open the property and click Verify. If Google says verification failed, do not remove either verification method; check the deployed URL and retry.
6. In Search Console → Sitemaps, submit `sitemap.xml`. Use URL Inspection on `/` and `/founder`, then request indexing.

## Important
- Google decides when/if pages are indexed and how they rank. Structured data and SEO do not guarantee a knowledge panel, photo display, rich result or AI answer citation.
- Phone number is public on the Founder page because it was explicitly provided for publication.
- This archive contains only files uploaded in this chat plus the new SEO assets. If your actual Render/GitHub project has additional folders/assets not uploaded here, preserve those folders when merging this package.
- Your existing app may expect other files (for example the optional intro video). This ZIP does not delete anything from the deployed project; merge the provided files into the existing project rather than wiping the service.
