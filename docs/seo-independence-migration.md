# SEO audit independence migration

Date: 30 December 2026 (UK)

## Approved outcome
Keep the working website at https://seo.aiconsultancy.org.uk/ available until a fully tested, independently hosted replacement is ready. GitHub is the authoritative source. Remove all runtime dependencies on Abacus.ai. No additional expenditure or changes to live DNS as part of preparation.

## Verified source and outstanding differences
- GitHub main is an older mirror. PR #2 (feature/report-downloads-email, 467417bc346befa6d412eda8d8bfec0bbc4ba677) is open and contains newer PDF, Word, client-email and contact-name work. This branch starts from that PR and carries forward Mark's sentence-case corrections.
- The original Abacus conversation is https://apps.abacus.ai/chatllm/agent?convoId=10e5c2782e. Its history describes a later SendFox integration and an export of nextjs_space. The export has not yet been downloaded and hash-verified here. Reported size 1,576,366 bytes; reported SHA-256 5353ca25244769488cc12c0a69a20f8bb81169db5fca5f59a9fdcd3d08682b60.
- Live homepage has the contact-name field. Cloudflare screenshot shows seo is an A record marked DNS only. Abacus app list explicitly associates the same domain with the SEO app. Do not assume GitHub main is the deployed revision.
- PR #2 still references Abacus LLM, transactional email, PDF generation and status polling, and the Abacus client script. It also uses PostgreSQL. The current production database and historical records must be exported privately, never committed to GitHub.
- The prior Abacus conversation reports a cached-audit path that bypasses SendFox lead capture; not independently tested. Explicitly test both new and cached audit submissions after migration.

## Implementation sequence
1. Obtain and inspect the original archive; verify size and checksum, reject unsafe archive paths, exclude secrets and generated files. Compare every file with PR #2 and preserve an original-source branch. Confirm if more recent versions exist.
2. Securely export the database schema and actual data; establish counts and reconcile after private import; retain backups. No customer details or credentials in GitHub. Use the existing Supabase PostgreSQL account if suitable and isolated.
3. Remove the Abacus browser script and use a portable server-side AI adapter with a configurable non-Abacus provider; compare existing available services and costs before selecting. Preserve validated JSON response schema. Keep a clear distinction between a website-based visibility estimate and actual search rankings.
4. Replace notification emails with an approved existing transactional route (Make or an existing authorised mail provider), retaining visitor confirmation, admin notice, report-email and purchase-interest behaviour. Verify actual delivery. Preserve SendFox consent, handling and deduplication; test both fresh and cached reports. Do not expose webhooks or credentials to clients.
5. Replace Abacus PDF creation/polling with independently generated printable reports; retain downloadable Word and PDF functions. Ensure no customer report can be retrieved by an unauthorised party.
6. Choose a compatible Cloudflare runtime for the full server-side app; assess Workers compatibility with Next.js, database, crawler, PDF generation and dependency lockfile before selecting. Do not deploy a static-only export that breaks the audit. Use a separate preview with synthetic data only; live forms/sends/transactions disabled by default.
7. Test mobile and desktop, URL validation and crawl restrictions, report scoring, error handling, cached audit, report links, Word/PDF exports, consent, database writes, notifications, SendFox and purchase interest. Validate security including SSRF protections for user-entered URLs, access control, secret isolation and rate limits. Verify no Abacus runtime references or outbound requests.
8. Confirm deployment rollback, then switch only the seo DNS record after successful testing and Mark's approval. Verify the public domain and real customer journey before closing the Abacus app/account.

## Current status
Migration preparation only. Sentence-case changes are included in this branch. Production code, DNS and data have not been changed; no deployment or build is asserted. The original archive and database export remain the next critical prerequisites. This branch is not production-ready.

## Export recovery update (30 December 2026)
- Abacus management console identifies the deployed version as **Add SendFox contact on new audit**, deployed 29 September 2026 at 5:52 PM (as displayed). The Abacus export agent identified checkpoint `60b901b`; source bytes have not yet independently verified that claim.
- An intervening version is labelled “Rename to Snapshot, remove paid offer, add closing promo”; the older GitHub PR may still contain a superseded paid-offer design. Do not reintroduce it without comparison against the exact deployed version.
- Original archive link displayed “Could not read this file”; alternate file-manager download also failed. A fresh, source-only ZIP was requested with no live changes or GitHub push; exact bytes pending.
- GitHub repository visibility is verified **public**. Never push an unreviewed archive, credentials, customer records, secrets, or database exports into it; use a private repository/backup for sensitive material if required, with owner approval before changing visibility.
