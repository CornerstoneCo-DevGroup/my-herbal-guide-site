# Cornerstone & Co Development Group LLC — corporate website

Source-owned, static company website intended for **https://cornerstoneco.dev/**.

## Status

**STAGING ONLY**: This folder is on the \`cornerstone-corporate-site-staging\` branch of the *My Herbal Guide marketing site repository* purely as an intermediate holding location. It is **not deployed** and does not change the existing marketing site or the production domain. Migrate these folder contents into a **new, public repository** owned by CornerstoneCo-DevGroup (recommended name: \`cornerstone-company-website\`) before publishing.

## Files

- \`index.html\` — corporate homepage, contact details, featured product.
- \`styles.css\` — responsive, no-build styles; no external assets or tracking.
- \`favicon.svg\` — original vector icon.
- \`privacy.html\` — initial privacy notice for this static corporate site only.
- \`robots.txt\` and \`sitemap.xml\` — search-engine discovery.
- \`CNAME\` — intended final host; activate only in standalone GitHub Pages repository.

## Deployment: do not change DNS first

1. Review that **Cornerstone & Co Development Group LLC** exactly matches the business's legal and D-U-N-S records; review product description and privacy language with the owner.
2. Create a new PUBLIC GitHub repository under \`CornerstoneCo-DevGroup\` called \`cornerstone-company-website\`. GitHub connector currently cannot create repositories or configure repository Pages settings.
3. Upload the *contents* of this folder to that new repository's \`main\` branch (not the containing folder). Keep the existing My Herbal Guide repositories untouched.
4. In new repository Settings → Pages, select **Deploy from a branch → main → /(root)**. Configure Custom domain as \`cornerstoneco.dev\`. If GitHub prompts for a domain ownership TXT record, add only the specified verification TXT via Squarespace before publishing.
5. When GitHub Pages deployment is successful and ownership/HTTPS instructions are understood, replace the currently Squarespace-directed website records ONLY:
   - Apex \`@\` A records → GitHub Pages 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153.
   - \`www\` CNAME → \`cornerstoneco-devgroup.github.io\` (use the host GitHub specifies on Pages setup).
   - Remove or update conflicting existing Squarespace HTTPS record only after review. Do not change unrelated records.
6. **Keep Google Workspace MX, SPF, DKIM, DMARC (if any), verification TXT, all mail-related CNAMEs, and nameservers unchanged.** Do not delete \`_domainconnect\` unless the domain provider directs it.
7. Verify \`https://cornerstoneco.dev/\`, \`https://www.cornerstoneco.dev/\`, privacy page, HTTPS certificate and send/receive mail at \`srogoski@cornerstoneco.dev\`.
8. Submit the working corporate website URL for organization enrollment with Apple Developer Program. Apple says the public website must function and be associated with the organization.

GitHub Pages docs: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

Apple requirements: https://developer.apple.com/help/account/membership/program-enrollment/

## Security and ownership

- No JavaScript dependencies, no contact form, no embedded secrets, no third-party trackers.
- Static files remain in Cornerstone-controlled GitHub source.
- No DNS changes, Apple enrollment changes, or external spending are made by this staging commit.
