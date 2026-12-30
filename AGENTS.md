# Documentation Project Instructions

## About This Project

- This is the RMZ developer documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration and navigation live in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Terminology

- Use "RMZ" (not "Dokan" or "rmz.sa") — the domain is **rmz.gg**
- Use "store" not "shop"
- Use "merchant" or "store owner" not "seller"
- Use "customer" not "buyer" or "user" when referring to end-users of a store
- Use "Merchant API" not "Shawarma API" in user-facing docs (Shawarma is the internal codename)
- Stores sell digital and physical products. Product types: `product`, `physical`, `code`, `service`, `subscription`, `license`, `course`
- Theme templates are Jinja. Never call them Twig or Liquid

## Style Preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, endpoints, and code references
- All content in English. The `ar/` folder holds Arabic copies that are not in the menu; keep `ar/merchant-api/subscriptions/` in step with the English pages
- Use Mintlify components: `CodeGroup`, `Note`, `Warning`, `Tip`, `Card`, `CardGroup`. Reuse a snippet with an import: `import RmzPlusRequired from "/snippets/rmz-plus-required.mdx";`, then `<RmzPlusRequired />`. `<Snippet file>` shows nothing
- Do not repeat the page title as a `#` heading: Mintlify already shows it
- Every API endpoint page must include: method badge, auth snippet, headers table, parameters table, CodeGroup examples (cURL, JavaScript, Python, PHP), success response JSON, and error responses table

## Accuracy

- The app's code is the truth. Check every field, limit, permission and error against it before you change a page
- Run every sample before you publish it, and show the real response with invented names
- Say so in the page when a feature is in beta or needs a plan

## Content Boundaries

- Document public APIs only — do not document internal admin/office endpoints
- Do not document the mobile app API (it is for internal use)
- Do not reference internal codenames (Shawarma, Hummus, Kebab) in user-facing content
- RMZ is a platform, not a seller — no refunds documentation; complaints are mediation only
