NDC Institution Sales Intelligence 360 - Public Read-Only Deployment

This folder is the ready-to-deploy static website.

Deploy:
1. Open Netlify > your NEW NDC Institution dashboard site.
2. Choose Deploys (or Add new project > Deploy manually).
3. Drag and drop THIS FOLDER's CONTENTS (index.html, app.js, config.js, style.css, _redirects, netlify.toml) into the deploy area.
4. Wait for Netlify to publish, then open the site URL.

The Supabase project URL and publishable key are already configured in config.js.
No service-role key or password is included.

Access:
- No login required.
- Public read-only access to the Institution dashboard reporting views.
- Database RLS limits the anonymous role to SELECT access and the reporting columns required by the dashboard.
- Do not use this public version for confidential or customer-restricted information.

This is separate from the existing Sales Management app. Do not deploy over the old Sales Management site.
