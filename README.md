# Elinlog

Hugo site served at https://elin.pocke.me/blog/.

## Build

```
git submodule update --init
rm -rf public
hugo
```

`publishDir` is `public/blog`, so the files land under `public/blog/`. Hugo only cleans `public/blog`, so run `rm -rf public` first; otherwise files left in `public/` by an older build are uploaded too.

## Deployment

Deployed as a Cloudflare Worker with static assets only (no Worker script), configured in `wrangler.toml`. Run the build above, then `wrangler deploy`. The same build can be set as the build command of Workers Builds (whether its build image provides Hugo and clones submodules is unverified).

The Worker serves `public/`, so the request path `/blog/...` maps to `public/blog/...`. It is attached to the routes `elin.pocke.me/blog` and `elin.pocke.me/blog/*`; `elin.pocke.me` itself is a different Worker. `workers_dev` and `preview_urls` are off, so the site is reachable only through these routes.

## Old domain

`elinlog.pocke.me` is 301-redirected by a Cloudflare Redirect Rule configured in the dashboard, not in this repository. The rule keeps the path and query string: `https://elinlog.pocke.me/posts/x/` goes to `https://elin.pocke.me/blog/posts/x/`.
