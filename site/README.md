# yogaedu.org home page (staged)

> TL;DR: The yogaedu.org home page, staged here until KA says yes to a Pages repo for it. Nothing here is served yet.

Why here: yogaedu.org today redirects to the GitHub org page. An org home page needs its own repo, `yogaedu-org/yogaedu-org.github.io`, and making a repo waits for KA's yes.

To go live (each step is KA's yes):
1. Create `yogaedu-org/yogaedu-org.github.io` and copy this folder's files to its root (index.html, fonts/, CNAME, .nojekyll).
2. Turn on GitHub Pages for it (branch main, root).
3. In Cloudflare: remove the yogaedu.org redirect rule to github.com/yogaedu-org, and point yogaedu.org at GitHub Pages (4 A records 185.199.108.153, .109.153, .110.153, .111.153, DNS only; www CNAME yogaedu-org.github.io).
4. Turn on "Enforce HTTPS" once GitHub has issued the certificate.

Side effect to expect: once the org site has the custom domain, GitHub serves the tools at yogaedu.org/<tool>/ and redirects the old yogaedu-org.github.io/<tool>/ addresses there, so existing links keep working.

Pañchāṅga Explorer is listed as "Coming soon" because its Pages address returns an error (Pages is probably off for that repo).
