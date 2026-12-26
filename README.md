# Thai Luong Ngoc - Cloudflare Worker

Deploy the supplied website to the existing Cloudflare Worker named `thailuongngoc`.

Cloudflare Workers Builds settings:
- Root directory: `/`
- Build command: `npm run build`
- Deploy command: `npx wrangler deploy`

The build extracts `website.zip` into `public/`. `wrangler.jsonc` configures Workers Static Assets.
Do not create a new Pages project or rename the Worker.
