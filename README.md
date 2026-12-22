# NAYAMA FARM website

Professional one-page business website for **NAYAMA FARM**, Bakadaji Mandinka, Central River Region, The Gambia.

## Site

- Host: existing Cloudflare Worker `nayamafarm`
- Live address: https://nayamafarm.nayama-farm.workers.dev/
- Deployment source: `main`, once merged and connected under **Cloudflare → Workers & Pages → nayamafarm → Settings → Builds**
- Site files: `public/`
- Deploy command: `npx wrangler deploy`
- No build command required. This is static HTML, CSS, JavaScript and local images.

## Updating

Edit `public/index.html` for content, navigation, contact details and styling.
Replace pictures under `public/assets/` with the same filenames, or update HTML references.
Commit to a branch, review, then merge to `main`. If Cloudflare Workers Builds is connected to this repository and branch, a successful build deploys the changes to the existing Worker URL.

## Important

The current agricultural imagery is generic representative imagery, not authenticated photographs of NAYAMA FARM. Replace with actual farm photos when they become available.

The contact email `sales@nayamafarms.com` requires a working mail service and MX records. The website does not provide email hosting or online payments.

For a future custom domain, update the social preview image URL in `public/index.html` and configure the domain in the Cloudflare Worker.
