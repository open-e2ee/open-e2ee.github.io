# OpenE2EE emergency status

This repository publishes the independent emergency status surface at
`https://open-e2ee.github.io/`.

Better Stack owns monitoring, on-call response, and the primary status page.
This static page remains available when OpenE2EE or Better Stack status DNS is
unavailable through Cloudflare. Keep the native `github.io` hostname. Do not
add a custom domain, provider API key, analytics, remote asset, or runtime
dependency.

## Post an incident

1. Edit only `status.json`.
2. Set `state` to `degraded`, `maintenance`, or `outage`.
3. List the affected public service names in `services`.
4. Write a short public `headline` and `message`.
5. Set `generatedAt` to the current UTC time in `YYYY-MM-DDTHH:MM:SSZ` format.
6. Run `node scripts/verify.mjs`.
7. Check the notice in `public/index.html` and `public/status.json`.
8. Open a pull request to `main`.

A merge to `main` publishes the notice.

To clear the notice, set `state` to `no-incident` and `services` to `[]`.
Restore the headline `No incident posted here`.
Set `message` to `Use this page if the primary status page is unavailable.`
Set a new `generatedAt` and repeat the checks before you publish.

The public document accepts only `generatedAt`, `headline`, `message`,
`services`, and `state`. Never add raw account, project, device, message,
attachment, group, provider, protocol, credential, or personal-resource
identifiers.
