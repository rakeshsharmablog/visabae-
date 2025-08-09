# VisaBae (Static Site for GitHub Pages)

A lightweight static site for VisaBae — Europass CV, Cover Letter, Visa & Job application assistance — with a preview **Jobs Search** section.

## Deploy on GitHub Pages (no build step)

1. Create a new GitHub repo named `visabae` (or any name).
2. Upload `index.html` to the root of the repo (or commit/push via git).
3. In GitHub: **Settings → Pages → Build and deployment → Source: `Deploy from a branch`**.
4. Select branch `main` (or `master`) and folder `/root`. Click **Save**.
5. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

### Custom Domain (optional)
- Buy/connect a domain (e.g., `visabae.com`), then in **Settings → Pages → Custom domain**, add your domain and set A/AAAA/CNAME per GitHub docs.

## Live Job APIs (next step)
Replace the mock search with real APIs via a tiny proxy backend (Node/Express) to respect API keys and CORS. Suggested providers: Adzuna, Jooble, EURES, and direct ATS feeds (Greenhouse, Lever, SmartRecruiters).

Example architecture:
- Frontend (this file): calls `/api/jobs?q=...&where=...`
- Backend: merges & normalizes data from providers, caches results 5–10 min, and returns JSON.

## Contact
- Phone/WhatsApp: +91 7042332860
- Email: contact@visabae.com (replace with your real email)
