# matta-legal

Public pages for the Matta app, served free by GitHub Pages.

| Page | File in this repo | Live URL |
| --- | --- | --- |
| Home | `index.html` | https://themattadev.github.io/matta-legal/ |
| Privacy policy | `privacy/index.html` | https://themattadev.github.io/matta-legal/privacy/ |

The app's Settings → Privacy policy link opens the privacy page. Its URL lives in
`src/lib/links.ts` (`PRIVACY_POLICY_URL`) in the private app repo, so keep this path the same.

## Updating the policy

1. Edit `privacy/index.html` on GitHub (pencil icon) and commit.
2. Change the "Effective date" line at the top to the day you publish the change.
3. For big changes, tell users in the app before they take effect.
4. Pages update about a minute after each commit.

Update the policy whenever the app starts collecting something new: Pro (RevenueCat),
phone calendar sync, wearables or AI suggestions.

Support: matta.support@gmail.com

This repo is public on purpose. Never put app code, keys or `.env` files here.
