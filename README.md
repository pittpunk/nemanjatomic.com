# nemanjatomicmsis.com

Personal professional site for Nemanja Tomić — a static, zero-dependency site
(plain HTML/CSS, no build step) designed for GitHub Pages.

## Structure

| File | Purpose |
|---|---|
| `index.html` | Landing page: bio → resume → contact links |
| `projects.html` | Database Downtime Predictor + SCI ↔ SOM Opportunity Platform |
| `styles.css` | All styling (neutral minimal, single accent color) |
| `404.html` | Not-found page |
| `CNAME` | Custom domain for GitHub Pages |
| `assets/headshot.jpg` | Optimized headshot (640×640) |
| `assets/Nemanja-Tomic-Resume.pdf` | Web-safe resume (home address & phone removed) |

## Preview locally

Open `index.html` in a browser, or serve the folder:

```powershell
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. **Create the repo.** On GitHub (account `NemanjaTomicIT`), create a new **public**
   repository named `nemanjatomicmsis.com` (any name works; this one is self-documenting).

2. **Push this folder:**

   ```powershell
   git remote add origin https://github.com/NemanjaTomicIT/nemanjatomicmsis.com.git
   git push -u origin main
   ```

3. **Enable Pages.** Repo → Settings → Pages → Source: *Deploy from a branch* →
   Branch `main`, folder `/ (root)` → Save.

4. **Custom domain.** In the same Pages settings, enter `nemanjatomicmsis.com` under
   Custom domain (the `CNAME` file in this repo keeps it set across deploys).
   Check **Enforce HTTPS** once the certificate is issued (can take ~15 minutes
   after DNS is correct).

## DNS setup (at your domain registrar)

If you haven't registered the domain yet, any registrar works (Cloudflare Registrar
and Namecheap are good choices — Cloudflare also solves the email step below).

Add these records:

| Type | Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `nemanjatomicit.github.io` |

## Email: contact@nemanjatomicmsis.com

The site displays `contact@nemanjatomicmsis.com`. Set up free forwarding to your
real inbox:

**Option A — Cloudflare Email Routing (recommended if DNS is on Cloudflare):**
Cloudflare dashboard → Email → Email Routing → create address
`contact@nemanjatomicmsis.com` → forward to your personal inbox. Cloudflare adds
the MX/TXT records automatically.

**Option B — ImprovMX (works with any registrar):**
Sign up free at improvmx.com, add the domain, then add at your registrar:

| Type | Name | Value | Priority |
|---|---|---|---|
| MX | `@` | `mx1.improvmx.com` | 10 |
| MX | `@` | `mx2.improvmx.com` | 20 |
| TXT | `@` | `v=spf1 include:spf.improvmx.com ~all` | — |

Send-from (not just receive) requires extra SMTP setup on either option; for a
"reply-to-employers" workflow, receiving + replying from your personal address
with the contact address in *Reply-To* is usually enough.

## Updating content

- **Resume:** edit the resume section in `index.html`, and regenerate
  `assets/Nemanja-Tomic-Resume.pdf` from the master Word resume (remember to keep
  home address/phone out of the web copy).
- **Projects:** edit `projects.html`. When a repo goes public, swap the
  "private repository" note for a direct GitHub link.
- Commit and push — GitHub Pages redeploys automatically in ~1 minute.
