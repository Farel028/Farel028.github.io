# Mercury Intelligence — GitHub Pages branding

These are public informational pages only, not the Mercury application or OAuth callback. Do not upload OAuth JSON, credentials, email, logs, backups, or server code to this repository.

## Publish (no paid domain required to try)

1. Sign into GitHub as Farel028. Create a public repository named `Farel028.github.io` if it does not already exist. If a user-site repository already exists, do not overwrite it; either add these pages to a separate directory or use a dedicated project repository and confirm its parent domain can be verified.
2. Extract this archive. Upload `index.html`, `privacy.html`, `terms.html`, `styles.css`, and optionally `.nojekyll` from the archive root. Review all text before committing. Only these public files are needed.
3. Repository Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
4. Open the published HTTPS URL shown by GitHub. Expected user-site URL: https://farel028.github.io/ . Confirm all three pages load publicly and links work.
5. In Google Search Console, using the Google account that owns the Cloud project, add a URL-prefix property for the exact published HTTPS origin. Choose HTML file upload or HTML tag verification. Upload the provided verification file at the required root path (or insert the provided meta tag inside index.html's head). Do not delete the verification file/tag after success.
6. In the new Google Cloud project, Google Auth Platform → Branding, attempt to add the verified domain `farel028.github.io` to Authorized domains. Use the actual published URLs for application home page, privacy policy, and terms. Acceptance of this free domain by OAuth Console is not guaranteed; do not use an unverified domain or unrelated URL as a workaround.
7. Save branding. Do not authorize production Gmail access until applicable restricted-scope, security, and key-custody gates clear. Verify whether Google requires brand verification to display the intended name and logo.

## Before production

The policy describes the reported pilot and intended architecture, not an independent compliance determination. Confirm actual processing/retention, account removal workflow, operator contact (the OAuth support email), credential encryption/key custody, hosting and backup behavior, and future AI processing before production. Update wording if implementation differs. No public support email was chosen for these pages; if desired add a dedicated public email after the owner approves it. No analytics, tracking scripts, sign-in forms or external assets are included.

Sources:
- https://developers.google.com/workspace/workspace-api-user-data-developer-policy
- https://support.google.com/cloud/answer/15549049
- https://developers.google.com/identity/verification/authentication-verification
- https://support.google.com/webmasters/answer/9008080
- https://docs.github.com/en/pages/quickstart
