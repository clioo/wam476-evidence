# WAM-476 visual evidence

Shareable blog preview page `/blog/preview/[token]` when the blog API fails.

- Scenario: stub blog API returns HTTP 500 for the preview read; pages opened at 1280x800, light color scheme.
- Before (`before-500.png`): baseline `webdany2k/wamanv2@1b182d0a` built for production; the unhandled `getServerSideProps` error renders Next.js's generic 500 page ("500 Internal Server Error.").
- After ES (`after-503.png`): PR head `webdany2k/wamanv2@e513511d` built for production; the same request answers HTTP 503 with the Spanish unavailable page, no draft content and no token.
- After EN (`after-503-en.png`): the same head and failure on `/en/blog/preview/<token>`, answering the English unavailable page.
- E2E video (`preview-unavailable-503.mp4`): `apps/web/e2e/blog-preview-unavailable.spec.ts` PASS against a production build of `e513511d` whose blog API answers 500.

Used in https://github.com/webdany2k/wamanv2/pull/1573 (Plane WAM-476).
