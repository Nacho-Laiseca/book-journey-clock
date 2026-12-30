# Private app clock

A small scheduled caller for an authenticated ChatGPT Site. This repository contains no application source, user data or credential values.

- Uses standard Linux runners and no third-party actions or packages.
- Never checks out source code or requests content access. Uses a short-lived, repository-scoped Actions token only to hand pending work to its next bounded batch.
- Starts when the private Site requests it. A five-minute schedule is a recovery backstop; GitHub schedules can be delayed substantially.
- Advances only work already admitted by the app. It cannot create a route, read account data or edit a profile.
- Stops immediately when the app has no pending work. Active batches are bounded to twelve steps and five minutes, with at most twenty continuations and three consecutive transient failures.
- An owner-requested diagnostic checks exactly one handoff on an idle queue. It creates no app work, then stops.
- Secrets stay in GitHub Actions: `APP_ORIGIN`, `SITES_SERVICE_TOKEN`, `APP_WAKE_KEY`. No credential, URL or response body is printed in logs.

The Site enforces its own authorization, fixed owner, leases and spending limits. A lost clock response does not authorize repeating an uncertain paid request.

The Site's private GitHub App has Actions write and mandatory metadata read access only to this repository. Its private key stays in the Site's server secrets; it is not stored here.

Standard GitHub-hosted runners are free for public repositories. A private repository uses the account's included compute allowance and may incur costs after it is exhausted: [GitHub billing documentation](https://docs.github.com/en/billing/concepts/product-billing/github-actions).
