# Bé vui học Việt - Anh

A mobile-friendly Vietnamese-English learning game for young children.

## GitHub Pages deployment

The `main` branch deploys automatically to GitHub Pages using the
`Deploy to GitHub Pages` workflow.

The site uses `chicdapperstore.com` as its custom domain. Configure these DNS
records with the domain provider:

| Type | Host | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

After DNS propagates, enable **Enforce HTTPS** in the repository's Pages
settings.
