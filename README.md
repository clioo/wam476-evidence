# WAM-476 visual evidence

Shareable blog preview page `/blog/preview/[token]` when the blog API answers 500.

- Scenario: stub blog API returns HTTP 500 for the preview read; page opened at 1280x800, light color scheme, Spanish route.
- Before (`before-500.png`): baseline `webdany2k/wamanv2@1b182d0a` built for production; the unhandled `getServerSideProps` error renders Next.js's generic 500 page ("500 Internal Server Error.").
- After (`after-503.png`): PR HEAD `webdany2k/wamanv2@6794ee73` built for production; the same request answers HTTP 503 with the blog's unavailable page, no draft content and no token.

Used in https://github.com/webdany2k/wamanv2/pull/1573.
