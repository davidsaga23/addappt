# addappt.studio

The studio's own page. Today it is a placeholder: one file, no build step,
no external requests.

```
addappt/
├── index.html   ← the whole page (styles inlined, mark as an inline SVG)
├── robots.txt   ← Disallow while it is a placeholder
└── .github/workflows/deploy.yml
```

## Hosting

The same cPanel account as the other projects. `addappt.studio` is its own
domain there with its own folder; `medilogs.addappt.studio` is a separate
subdomain that points at the MediLogs folder and is deployed from the
`FamilyHealth` repo, not this one.

## Deploying

Push to `main` and the workflow uploads the files over FTPS. It needs three
secrets (repo → Settings → Secrets and variables → Actions):

| Secret | What |
|---|---|
| `FTP_SERVER` | cPanel → FTP Accounts → Configure FTP Client |
| `FTP_USERNAME` | an FTP account whose home is this site's folder |
| `FTP_PASSWORD` | its password |

Optional variable `FTP_SERVER_DIR` (default `./`) if the account's home is
above the site folder. Until the secrets exist the workflow skips itself,
so the repo stays green.

## When the real site replaces this

1. Delete the `noindex` line from `index.html`.
2. Replace `robots.txt` with `Allow: /`.
3. Add an `og:image` so shared links show a preview.
4. Uncomment the contact address in the footer once that mailbox exists.
