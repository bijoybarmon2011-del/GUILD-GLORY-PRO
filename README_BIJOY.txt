BIJOY GLORY PRO — Railway deployment package

Branding:
- Website title and visible branding: BIJOY GLORY PRO.
- New emblem installed at assets/guild-emblem.png.
- New guest nickname prefix/default: BIJOY_.
- Guest generator defaults and dashboard fallback nicknames use BIJOY.

Railway:
- Procfile starts the aiohttp web app with `python app.py`.
- app.py reads Railway's PORT environment variable (fallback 8080).
- Set Railway Variables as needed, including ADMIN_PASSWORD and any API credentials required by your existing app.
- Do not publish secrets in the repository.

Admin route:
- /admin-panel

Note:
- This package changes branding and guest nickname prefixes, and adds standard Railway startup configuration.
- It does not guarantee that third-party game services or account-generation endpoints remain available.
