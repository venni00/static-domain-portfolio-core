# Static Domain Portfolio — core

Reusable Tinyjam-based static generator and Cloudflare Worker. Node 22+ (CI uses 24). No database or inquiry forms.

## Initial commit (iOS / Working Copy)

Import the files into the repository, commit and push to `main`. In GitHub Actions, run **Initialize or publish release** on `main`. It generates and commits the lockfile, tests the code and publishes the tag `v1.0.0` from the tested commit. No local Node.js or terminal needed. For later releases, increment `version` in `package.json` before running the same workflow; never move an existing tag. Pull the bot's lockfile commit into Working Copy.

## CLI

`sdp validate [--production]`, `sdp build`, `sdp test`, `sdp preview [--build-only]`, `sdp gallery [--build-only]`, `sdp deploy`. Use `--project PATH` and `--themes PATH` to work with local checkouts. Preview/gallery bind to localhost:4173 (override with `--port`). The project root needs the three YAML files and a JSON-compatible `wrangler.jsonc`.

### Architecture

`config.mjs` validates and resolves currency and theme. `build.mjs` selects each theme in Node before invoking Tinyjam once on a generated source tree. Every root has an `index.ejs`, a sanitized `view.yml`, static includes and assets; this avoids dynamic EJS includes and temporary Markdown. The source directory is discarded/recreated on builds. Only `dist` is public; `.sdp/worker` holds the Worker-only configuration. `dist/portfolio` contains no structured price metadata. Sold domains are omitted from the list, render a sold page, and cannot receive new aliases. Removing a domain removes its generated route; existing signed addresses for removed/sold domains become invalid.

The Worker handles HTTP requests and inbound email. Only known hostnames and approved public asset paths are routed. Contact POST validates origin, body, a location-local rate limiter, and a Turnstile token (hostname/action). HMAC aliases contain a 40-bit domain identifier with collision checks, an expiry and random nonce, authenticated by a 96-bit truncated HMAC-SHA256. The local part remains within SMTP limits. Aliases are bearer addresses: anyone who obtains one can mail it until expiry. They cannot be individually revoked without adding state. Rotating the key invalidates all previous aliases. Replying from your private mailbox can reveal that mailbox.

`npm test` exercises dependency-free alias generation, tampering, expiration, routing, and mocked Turnstile/email. The themes CI and deployment CI exercise the actual Tinyjam build. No live Cloudflare or SMTP calls are made by tests.

## References

- https://github.com/mourner/tinyjam
- https://github.com/mourner/yeahjs (static include paths)
- https://developers.cloudflare.com/workers/static-assets/
- https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/
- https://developers.cloudflare.com/turnstile/get-started/server-side-validation/
- https://developers.cloudflare.com/workers/runtime-apis/handlers/email/
