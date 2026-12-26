# thiis-is-toc

Terms, Privacy Policy and Cookie Policy for thiis.is, as Markdown. This repo is **public**.

## Merging can email every user

A push to `master` with `"notify": true` and a new `version` in `meta.json` emails users. A daily job sends the remainder while `notify` stays true. Never set `notify`, bump `version`, merge or run the workflow unless asked.

## Layout

| Path | Purpose |
|---|---|
| `content/*.md` | The documents |
| `meta.json` | Version, effective date, notice summary and company details |
| `.github/workflows/publish.yml` | Sends the change notice through the API |

## Making a change

- **Typos:** edit the text, leave `version` alone.
- **Material changes:**
  1. Bump `version`, set `effectiveDate` after the email will go out, and write `summary`, which is sent word for word.
  2. Deploy the API with a matching `CurrentTermsVersion` first, or the workflow fails with `409`.
  3. Merge here, then redeploy `thiis-is-ui`, which fetches this text at build time.

## Rules

- Use `{{company.*}}` tokens for company details; the values live in `meta.json`.
- Do not invent legal claims. Describe what the product does, and flag wording that needs a lawyer.
- When a feature changes what data is collected or shared, check all three documents.
