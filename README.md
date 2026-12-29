# Private app clock

A small scheduled caller for an authenticated ChatGPT Site. This repository contains no application source, user data or credential values.

- Uses standard Linux runners and no third-party actions or packages.
- Requests no GitHub repository permissions and never checks out source code.
- Runs approximately every five minutes; GitHub schedules can be delayed.
- Advances only work already admitted by the app. It cannot create a route, read account data or edit a profile.
- Stops immediately when the app has no pending work. Active batches are bounded to twelve steps and five minutes.
- Secrets stay in GitHub Actions: `APP_ORIGIN`, `SITES_SERVICE_TOKEN`, `APP_WAKE_KEY`. No credential, URL or response body is printed in logs.

The Site enforces its own authorization, fixed owner, leases and spending limits. A lost clock response does not authorize repeating an uncertain paid request.

Standard GitHub-hosted runners are free for public repositories. A private repository uses the account's included compute allowance and may incur costs after it is exhausted: [GitHub billing documentation](https://docs.github.com/en/billing/concepts/product-billing/github-actions).
