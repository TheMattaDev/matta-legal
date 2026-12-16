matta-legal
Public pages for the Matta app, served free by GitHub Pages.

Page	File in this repo	Live URL
Home	index.html	https://themattadev.github.io/matta-legal/
Privacy policy	privacy/index.html	https://themattadev.github.io/matta-legal/privacy/
Terms of use	terms/index.html	https://themattadev.github.io/matta-legal/terms/
The app's Settings → Privacy policy and Terms of use links open these pages, and the friends feed's join card links to the terms. The URLs live in src/lib/links.ts (PRIVACY_POLICY_URL, TERMS_URL) in the private app repo, so keep these paths the same.

The community rules in section 4 of the terms must match src/features/social/communityTerms.ts.

Updating the policy or terms
Edit privacy/index.html or terms/index.html on GitHub (pencil icon) and commit.
Change the "Effective date" line at the top to the day you publish the change.
For big changes, tell users in the app before they take effect.
Pages update about a minute after each commit.
Update the policy whenever the app starts collecting something new: Pro (RevenueCat), phone calendar sync, wearables or AI suggestions.

Support: matta.support@gmail.com

This repo is public on purpose. Never put app code, keys or .env files here.
