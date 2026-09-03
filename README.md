# Push2Swim support website

Static support and privacy pages for **JasonMakesApps**. This repository contains website files only, not the iOS app source.

## Files

- `index.html`: support, contact information and troubleshooting.
- `privacy.html`: privacy policy covering the app, optional support emails and hosting.
- `styles.css`: local responsive styles; no third-party fonts or scripts.
- `app-icon.png`: existing Push2Swim artwork, copied without modification.
- `.nojekyll`: serve the files as static content.

## Publish using GitHub Pages

1. While signed in as **JasonMakesApps**, create a new **public** repository called **push2swim**. A public website-only repository does not require publishing the app source.
2. Upload the files listed above, plus this README, into the repository root. Upload the individual extracted files, not a ZIP and not the enclosing folder. `index.html` must be at the top level.
3. Commit the uploaded files to the repository's default branch, normally `main`.
4. Open the repository's **Settings → Pages**. Choose **Deploy from a branch**, select the branch containing the files and **/(root)**, then save. Interface labels may vary.
5. Wait for GitHub to report a successful Pages deployment. Use the published address shown there and enable **Enforce HTTPS** if offered.
6. Open both pages in a private/logged-out browser on a phone. Check the contact email, links and readable layout. Send a test support email yourself to confirm that the mailbox receives it.

Website addresses (available after the Pages deployment succeeds):

- Support: `https://jasonmakesapps.github.io/push2swim/`
- Privacy: `https://jasonmakesapps.github.io/push2swim/privacy.html`

No domain purchase, package installation, build command, analytics account or API key is needed for these static files. Do not upload your Xcode project, workout databases, credentials or other personal files.

## Owner review before publishing

Confirm that the public contact `17-born.sud@icloud.com` is monitored. Read the privacy text, including handling and retention of support emails, and keep it aligned with your actual practice.

This is an informational support/documentation website: no checkout, payments, accounts, forms or hosted app service. Keep it that way. GitHub restricts using Pages primarily for commercial transactions or commercial SaaS; see [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits). The guidance was checked on 3 September 2026.

## Finish the app release gate

After both public pages work, set `P2SSupportURL` and `P2SPrivacyPolicyURL` in **both Debug and Release** build settings to the verified URLs. Rebuild and check **Settings → Privacy & Data** in Push2Swim. Use the same URLs in App Store Connect. Until those steps are verified, P0.3 remains open.
