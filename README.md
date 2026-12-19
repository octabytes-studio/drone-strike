# Drone Strike — launch site and legal pages

Public launch site for **Drone Strike**, the portrait tactical air assault game by **OctaBytes**. Static HTML, CSS and dependency-free JavaScript published with GitHub Pages.

Base URL: **https://octabytes-studio.github.io/drone-strike/**

## Live pages

| Page | URL | Used for |
|---|---|---|
| Home | https://octabytes-studio.github.io/drone-strike/ | Marketing / developer website |
| Privacy policy | https://octabytes-studio.github.io/drone-strike/privacy.html | App Store + Google Play privacy policy URL |
| Terms of service | https://octabytes-studio.github.io/drone-strike/terms.html | Terms / EULA |
| Delete your account | https://octabytes-studio.github.io/drone-strike/delete-account.html | Google Play account-deletion URL and in-app deletion help |
| Contact and support | https://octabytes-studio.github.io/drone-strike/contact.html | App Store Support URL and Play support contact |
| Licences and credits | https://octabytes-studio.github.io/drone-strike/licenses.html | Font, open-source, art and trademark notices |
| 404 | https://octabytes-studio.github.io/drone-strike/404.html | Not-found page |
| Robots | https://octabytes-studio.github.io/drone-strike/robots.txt | Crawler rules |
| Sitemap | https://octabytes-studio.github.io/drone-strike/sitemap.xml | Search indexing |
| Manifest | https://octabytes-studio.github.io/drone-strike/site.webmanifest | Web app metadata |

## Store console fields

| Field | URL / value |
|---|---|
| Privacy Policy URL | https://octabytes-studio.github.io/drone-strike/privacy.html |
| Support URL | https://octabytes-studio.github.io/drone-strike/contact.html |
| Account Deletion URL | https://octabytes-studio.github.io/drone-strike/delete-account.html |
| Marketing URL | https://octabytes-studio.github.io/drone-strike/ |
| Developer Website | https://octabytes-studio.github.io/drone-strike/ |
| EULA / Terms | https://octabytes-studio.github.io/drone-strike/terms.html |
| Support email | octabytes.studio@gmail.com |
| app-ads.txt | Not used — Drone Strike has no advertising SDK. Do not add a project-level file; the hostname root file belongs to other OctaBytes apps. |

The app's Settings → More links read `PRIVACY_URL`, `TERMS_URL` and `SUPPORT_EMAIL` at build time. In this game repository those values are set to the live URLs above and `octabytes.studio@gmail.com` in `env/prod.json`, `env/dev.json` and `env/example.json` (the two real env files are local and git-ignored; rebuild with your normal `--dart-define-from-file` flow after changing them).

## Pre-launch status

- **Store links:** Drone Strike is not live on the App Store or Google Play yet. The hero and final call-to-action show clearly labelled “Coming soon” blocks instead of dead links. When the listings go live, replace the `.store-btn.is-soon` blocks in `index.html` with real links (using official Apple/Google badges and their usage rules) and update this README.
- **Version:** `1.0.0` build `2`. Bundle/application ID: `com.dronestrike.play`. Platforms: iOS 15+ and Android 8.0+ (minSdk 26).
- **Screens:** the nine screens in `index.html` are renders from the project's design reference (390 × 844), not device captures; the page says so. Replace them with real device captures before or after launch if the final UI differs.
- **Purchases:** eight Gem products (two one-time bundles and six Gem packs) via Apple In-App Purchase and Google Play Billing. No subscriptions and no ads.
- **Account deletion:** in-app path is Settings → Delete account → type `DELETE` → Delete forever; it calls the Supabase `delete-account` Edge Function and clears account-scoped local data. The web page adds a verified email request path for users who cannot open the app.

## Before store submission

- Paste the Privacy Policy, Support, Account Deletion, Marketing and Developer Website URLs above into App Store Connect and Google Play Console.
- **App Store privacy:** declare account identifiers (guest/anonymous ID and linked provider ID; email if linked), gameplay content/user progress, purchase history, usage data/analytics (when Firebase is enabled) and diagnostics if collected by your Firebase setup. No advertising data, no tracking, no ATT prompt. The policy says analytics events can be retained up to 14 months — set Firebase data retention to match if analytics is enabled.
- **Google Play Data safety:** declare account info, app activity (gameplay progress and in-app actions), purchase history and analytics (when enabled); no ads; no advertising ID; data encrypted in transit; account deletion available in app and at the URL above. Complete the target audience/content rating questionnaire to match the game's planned 12+/Teen rating.
- **Firebase Analytics:** the repository ships credential-free placeholder options, so analytics stays off until Firebase project options are generated. If you enable it, update the store declarations and consider adding a regional consent prompt before an EEA/UK release; the current policy discloses that the build has no separate analytics opt-out.
- **Sign in with Apple:** the in-app deletion deletes the Supabase user, but does not call Apple's token-revocation endpoint. Revoke Apple tokens in the delete-account flow before relying on App Store review approval.
- **Do not commit secrets:** never commit `env/prod.json`, Supabase service-role keys, Firebase generated project files if policy forbids them, or store credentials to this website repository.

## Updating the site

1. Edit the HTML, CSS, JS or images in this repository.
2. Validate from the game repository:

   ```sh
   python3 ~/.config/opencode/skills/launch-site/scripts/check_site.py \
     --site .launch-site/site \
     --base-url https://octabytes-studio.github.io/drone-strike \
     --readme .launch-site/site/README.md
   ```

3. Commit and push to `main`. GitHub Pages serves the repository root; `.nojekyll` is included so files are served as-is.
4. Keep `privacy.html`, `terms.html`, `delete-account.html`, `contact.html` and the store console answers in sync whenever data practices, SDKs, pricing or the deletion flow change.

## Contact

**OctaBytes** — developer of Drone Strike  
Email: **octabytes.studio@gmail.com**  
Privacy requests: subject “Privacy request”  
Data deletion: subject “Drone Strike data deletion request”

This site sets no cookies and runs no analytics, third-party fonts or embedded media.
