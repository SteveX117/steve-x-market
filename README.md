# Steve X Market

Responsive static storefront starter for Cloudflare Workers Static Assets.

## Deploy with Cloudflare

1. In Cloudflare, open Workers & Pages and create/import a Worker from this GitHub repository.
2. Set the deploy command to `npx wrangler deploy`.
3. Keep `wrangler.toml` in the repository root; it points Cloudflare Static Assets at the repository root.
4. Push commits to `main` to redeploy.

## Storefront

- Mobile responsive landing page and digital product cards
- USD pricing display
- Telegram support link: `https://t.me/Steveexe2`
- Editable announcement, featured event, WhatsApp number and demo products in the browser-side Admin panel

**Note:** The included Admin panel saves edits in the current browser using local storage. It is a demo editor, not a secure shared database/CMS: edits do not automatically appear for other visitors. For real shared product management, add authenticated admin access and a backend/database before using it for customer orders.

Replace sample products and prices with your real catalog before launch.
