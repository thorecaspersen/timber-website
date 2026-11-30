# timber.thore.me

The public site for **Timber**: landing page, privacy policy, support and terms.

Served by **GitHub Pages from the `main` branch**. No build step and no GitHub Action: plain
HTML, published as is. Editing a file here puts it live in about 30 seconds.

| Path | File |
|---|---|
| `/` | `index.html` |
| `/privacy/` | `privacy/index.html` |
| `/support/` | `support/index.html` |
| `/terms/` | `terms/index.html`, the terms of use, in addition to Apple's standard EULA |
| `/delete-account/` | `delete-account/index.html`, how to delete an account with or without the app |
| `/tos/`, `/eula/` | redirects to `/terms/`, so a guessed URL still lands |

`CNAME` holds the custom domain. Do not delete it: Pages resets the domain without it.

Every page is Danish first, then English. **No dashes as punctuation** in the copy, the app's
own rule for user-facing text.

## Why this is a separate repo

The app repo is private, and GitHub Pages on a private repo needs a paid plan. Pages from a
branch spends no Actions minutes. `kurven-website` is the same setup.

## DNS

`timber.thore.me` uses **A records**, not a CNAME: Clerk's production records
(`clerk.timber.thore.me`, `accounts.…`, `clkmail.…` and two DKIM entries) live *below* this
name, and a CNAME at a node above them is provider dependent behaviour.

```
timber  A  185.199.108.153
timber  A  185.199.109.153
timber  A  185.199.110.153
timber  A  185.199.111.153
```

## Mail

The public contact address is **`timber@thore.me`**, an alias in one.com's E-mail product for
`thore.me`, forwarding to the owner's private mailbox.

## What the privacy policy states (check against the app when it changes)

- Without an account nothing reaches the server (`APIAuth`: no session, no request).
- Azure North Europe; database backups 14 days; Application Insights 30 days.
- Account deletion: hidden at once, erased by `AccountPurge` after 30 days, backups 14 days later.
- Location: one fix at about 100 m per drink, water, meal or party end; "Always" only for
  starting a drink from the Lock Screen.
- Claude drafts pass through the server as a push and are not stored; a connector key stops
  working when Claude is signed out.
