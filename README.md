# Sveltia CMS Additions on Cloudflare Workers

This repository deploys [Sveltia CMS Additions](https://github.com/sveltia/sveltia-cms-additions) to Cloudflare Workers. It only contains configuration: the code comes from the `@sveltia/cms-additions` npm package.

See the [setup guide](https://github.com/sveltia/sveltia-cms-additions/blob/main/docs/setup.md) for connecting the CMS and the first-run wizard.

## Updating

Dependabot checks daily and opens a pull request when a new version is released. Minor and patch updates merge themselves (`.github/workflows/dependabot-auto-merge.yml`), and Workers Builds deploys them. Major updates wait for you to review and merge. You can also change the version of `@sveltia/cms-additions` in `package.json` yourself.

Don’t change `wrangler.jsonc` unless the release notes ask you to. There are two exceptions. One is `name`, before the first deploy, when you deploy more than one copy to the same Cloudflare account: two Workers with the same name are one Worker. The other is the `send_email` binding for [signing in with a link sent by email](https://github.com/sveltia/sveltia-cms-additions/blob/main/docs/setup.md#signing-in-with-a-link-sent-by-email). To serve several sites, you can also use [tenants](https://github.com/sveltia/sveltia-cms-additions/blob/main/docs/setup.md#several-sites-on-one-worker) in a single Worker.
