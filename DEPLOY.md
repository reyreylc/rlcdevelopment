# RLC Development Solutions — Deploy Guide

This folder (`dist/`) is a complete, production-ready static website. Below are step-by-step instructions to publish it at **rlcdevelopment.com** and redirect **lopezcalderon.com** to it.

---

## 1 · Push the site to GitHub

1. Go to **github.com → New repository**
2. Name it: `rlcdevelopment-com` (or anything you like)
3. Make it **Public** (required for free GitHub Pages)
4. Don't initialize with README — leave it empty
5. After creating, you'll see a "quick setup" page

**Upload the files:**
- Easiest way: click **"uploading an existing file"** on the new repo page
- Drag every file and folder *inside* `dist/` into the upload area (NOT the `dist` folder itself — its contents)
- That includes: `index.html`, `404.html`, `CNAME`, `assets/` folder, all the `.jsx` files
- Commit message: "Initial site"
- Click **Commit changes**

---

## 2 · Enable GitHub Pages

1. In the repo, go to **Settings → Pages**
2. Under "Source", choose **Deploy from a branch**
3. Branch: **main**, folder: **/ (root)**
4. Click **Save**
5. Wait ~60 seconds. GitHub will give you a URL like `https://yourname.github.io/rlcdevelopment-com/` — visit it to confirm the site loads.

---

## 3 · Point rlcdevelopment.com at GitHub Pages (GoDaddy DNS)

1. Log into **GoDaddy → My Products → rlcdevelopment.com → DNS**
2. **Delete** any existing A records pointing to GoDaddy parking pages
3. **Add four A records** (apex domain → GitHub Pages IPs):

   | Type | Name | Value |
   |------|------|-------|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |

4. **Add a CNAME for www** so `www.rlcdevelopment.com` also works:

   | Type | Name | Value |
   |------|------|-------|
   | CNAME | www | yourname.github.io |

5. Save. DNS may take 5–60 minutes to propagate.

---

## 4 · Tell GitHub Pages about the custom domain

1. Back in **Settings → Pages** on your repo
2. Under "Custom domain", enter: `rlcdevelopment.com`
3. Click **Save**
4. Wait ~5 minutes, then check **Enforce HTTPS** (becomes available once GitHub provisions the SSL cert)

The `CNAME` file is already in the upload, so this should "just work."

---

## 5 · Redirect lopezcalderon.com → rlcdevelopment.com

In **GoDaddy → My Products → lopezcalderon.com**:

1. Click **Manage DNS**
2. Click **Forwarding** (in the menu) → **Add forwarding**
3. Forward to: `https://rlcdevelopment.com`
4. Type: **Permanent (301)**
5. Settings: **Forward only** (NOT "with masking" — masking is bad for SEO)
6. Save

Now anyone visiting `lopezcalderon.com` (or `www.lopezcalderon.com`) gets bounced to your new site.

---

## 6 · Verify everything works

After ~30 minutes:
- [ ] `https://rlcdevelopment.com` loads the new site
- [ ] `https://www.rlcdevelopment.com` also loads it
- [ ] Lock icon shows in browser (HTTPS working)
- [ ] Submit the contact form — confirm you get an email
- [ ] Visit `https://lopezcalderon.com` — should redirect to rlcdevelopment.com
- [ ] **Test OG image:** paste `https://rlcdevelopment.com` into a LinkedIn message draft (don't send) — preview card should show with your custom image
- [ ] **Test analytics:** visit the live site, then check Google Analytics (Admin → Data Streams → your stream → "Real-time") — you should appear

---

## What's wired in this build

- **Hero variant A2** — centered headline + right-bleed budget photo watermark
- **Formspree** — `https://formspree.io/f/xlgalrwk` (contact form already submits to your email)
- **Google Analytics 4** — `G-9D4QHZ31N3` (loads on every page)
- **Open Graph card** — `assets/og-image.png`, shown when sharing links on LinkedIn/X/Slack/iMessage
- **Schema.org structured data** — helps Google show rich results in search
- **Mobile responsive** — hamburger nav and stacked layouts under 760px
- **404 page** — branded fallback for bad URLs
- **Loading splash** — RLC mark while React boots

---

## Updating the site later

To change copy:
1. Edit any `.jsx` file in the repo via GitHub's web UI (pencil icon)
2. Commit — GitHub Pages redeploys automatically in ~60 seconds

To change the homepage hero:
- Edit `dist/index.html` line: `<RLCSite heroOverride="centered" budgetTreatmentOverride="rightBleed" hideTweaks />`
- Options: `heroOverride` = `"centered"`, `"editorial"`, or `"markart"`; `budgetTreatmentOverride` = `"card"`, `"rightBleed"`, or `"fullBleed"`

---

## Cost summary

- **GitHub Pages:** free
- **GoDaddy domain:** what you already pay (~$15/yr)
- **Formspree:** free up to 50 submissions/month
- **Google Analytics:** free
- **Total ongoing:** $0/mo + your domain renewal

---

Questions or stuck on any step? Send a screenshot of where you are and I'll talk you through it.
