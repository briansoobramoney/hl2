# H&L Signs Website

This is a React + Vite + Tailwind project configured for deployment on **Netlify**.

## 🚀 Development

Run locally:

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

Preview production build:

```bash
npm run preview
```

---

## 🌐 Deploy to Netlify

### Netlify Settings
- **Base directory:** (leave blank)
- **Build command:** `npm run build`
- **Publish directory:** `dist`

### Environment Variables
Already included in `netlify.toml`:

```toml
[build.environment]
  NODE_VERSION = "18"
  NPM_FLAGS = "--legacy-peer-deps"
```

### Routing (React Router Support)
Handled in `netlify.toml` with:

```toml
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### First Deploy (Manual Upload)
1. Create a zip of the project (files must be at root, not inside a folder).
2. Go to **Netlify → Deploys → Upload deploy**.
3. Upload the zip.

### Deploy via Git (Recommended)
1. Push this repo to GitHub/GitLab/Bitbucket.
2. Connect the repo to Netlify.
3. Netlify will automatically build & deploy.

---

✅ After deploy, your site will be live on a Netlify subdomain, and you can add a custom domain from the dashboard.
