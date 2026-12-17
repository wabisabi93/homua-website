# HOMUA website

A responsive one-page website for HOMUA, an independent music agency.

## Stack
- Plain HTML and CSS
- No framework, build step or runtime dependencies
- Responsive navigation and layout
- Contact links use hello@homua.world

## Deploy on Vercel
1. In Vercel, choose **Add New → Project**.
2. Import `wabisabi93/homua-website` from GitHub.
3. Set **Framework Preset** to **Other**.
4. Leave the build command empty.
5. Set the output directory to `.` (repository root).
6. Deploy.
7. In **Project → Settings → Domains**, add `homua.world` and optionally `www.homua.world`.
8. Follow the DNS instructions Vercel displays. Do not change email-related MX, SPF, DKIM or DMARC records while connecting the website.

The site is served directly from `index.html`.
