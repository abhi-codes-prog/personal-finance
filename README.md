# Personal Finance website

Static website for the Android production OAuth project. No application source, APK, data, secrets or JavaScript is included.

## Before publishing
1. Open index.html in a text editor and replace both instances of `YOUR_SUPPORT_EMAIL` with a real email address that you agree to make public. Review all policy statements and terms against the actual release and your operating practices, and adjust the effective date if needed. These are drafts, not legal certification.
2. Create a **public** GitHub repository named `personal-finance` (or a separate site repo of your choice). Upload the contents of this directory, not the ZIP and not the Android source.
3. In Settings → Pages, choose Deploy from a branch, main, /(root), Save. Open the actual published URL shown by GitHub. Check Home, Privacy and Terms in a private browser.
4. Verify ownership using Google Search Console with the Google account that is an owner/editor of the production Cloud project. A URL-prefix property and HTML tag or file verification may work for the hosted site. Keep the verification token in place. Google must accept the relevant authorized domain; if the shared github.io host is not accepted for OAuth verification, use an owned custom domain mapped to Pages and verify that domain. Free hosting alone does not guarantee OAuth approval.
5. In Google Auth Platform → Branding, enter actual HTTPS URLs, for example https://YOUR-GITHUB-USERNAME.github.io/personal-finance/ and the same prefix plus privacy.html and terms.html. Enter the authorized domain that Google accepts and that you can verify. Save and complete applicable verification. Keep Testing mode until required configuration and release testing pass.

## References
- https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance
- https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification
- https://developers.google.com/terms/api-services-user-data-policy
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://support.google.com/webmasters/answer/9008080
