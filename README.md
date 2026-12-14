# Satguru Interiors & Decor – Website

Static website (plain HTML/CSS/JS, no build step) for Satguru Interiors & Decor – painting and interior solutions across Nashik, Mumbai, Gujarat and Pune.

## Structure

```
index.html        # the whole site (Home, About, Services, Contact)
images/           # photos used by the site
netlify.toml      # Netlify settings
vercel.json       # Vercel settings
robots.txt
```

The four pages live inside `index.html` and switch using `#home`, `#about`, `#services`, `#contact`, so no server rules are needed on any host.

## Upload to GitHub

1. Create a new repository on github.com (for example `satguru-interiors-decor`). Leave "Add a README" unticked.
2. On the empty repo page click **uploading an existing file**, drag in everything from this folder (including the `images` folder), then **Commit changes**.
   Or from a terminal inside this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/satguru-interiors-decor.git
   git push -u origin main
   ```

## Connect GitHub to each host

Use these settings on every host: **Branch** `main`, **Build command** empty, **Output / publish directory** `.` (the repo root).

### Netlify
1. Add new site → **Import an existing project** → GitHub → choose the repo.
2. Leave the build command empty and publish directory as `.` (already set by `netlify.toml`). Deploy.
3. Every push to `main` redeploys automatically. Add your domain under **Domain management**.

### Vercel
1. Add New → **Project** → import the GitHub repo.
2. Framework Preset: **Other**. Leave Build Command empty and Output Directory `.`. Deploy.
3. Every push to `main` redeploys automatically. Add your domain under **Settings → Domains**.

### Hostinger
Hostinger shared and Business plans can pull from GitHub (hPanel → **Advanced → Git**):
1. Repository: `https://github.com/<your-username>/satguru-interiors-decor.git`, branch `main`, install path: leave empty for `public_html`.
2. For a private repo, add the SSH deploy key that hPanel shows under the repo's **Settings → Deploy keys** on GitHub.
3. Click **Create**, then **Deploy**. Turn on **Auto deployment** and copy the Webhook URL into the repo's **Settings → Webhooks** (content type `application/json`, "Just the push event") so each push updates the site.

If your Hostinger plan has no Git option, upload `index.html` and `images/` into `public_html` using File Manager instead.

## Editing

Change text directly in `index.html` (search for the wording you want), commit, and the hosts redeploy. Replace any photo by uploading a new file with the same name into `images/`.

## Contact details used on the site

Phone / WhatsApp: +91 98234 43913 · Damodar Nagar, Pathardi Phata, Nashik, Maharashtra 422010
