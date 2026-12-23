# Elinlog

Hugo site served at https://elin.pocke.me/blog/.

## Build

```
git submodule update --init
hugo
```

`publishDir` is `public/blog`, so the files land under `public/blog/`.

## Deployment

Deployed as a Cloudflare Worker with static assets only (no Worker script), configured in `wrangler.toml`. It serves `public/`, so the request path `/blog/...` maps to `public/blog/...`. The Worker is attached to the routes `elin.pocke.me/blog` and `elin.pocke.me/blog/*`; `elin.pocke.me` itself is a different Worker.

## Old domain

`elinlog.pocke.me` is 301-redirected to https://elin.pocke.me/blog/ by a Cloudflare Redirect Rule configured in the dashboard, not in this repository.
