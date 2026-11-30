# TorahRoad.org

A Messianic biblical publication for Parasha readings, biblical principles, Messianic studies, and respectful dialogue.

## Current starter

- Astro content-driven site
- Responsive editorial/ministry hybrid design
- Article collection stored as Markdown in GitHub
- Initial sections: Home, Parasha, Biblical Principles, Messianic Studies, Biblical Questions, About
- Decap CMS admin interface scaffold at `/admin`

## Local development

```bash
npm install
npm run dev
```

Build:

```bash
npm run build
```

## GitHub and Cloudflare

This project is intended for the repository `beitoftruth/torahroad.org`.

For a static Astro site on Cloudflare Pages, use:
- Build command: `npm run build`
- Build output directory: `dist`

Connect the repository to Cloudflare Pages and add `torahroad.org` as the custom domain after the preview deployment is working.

## Important setup still required

1. Configure secure Decap CMS authentication using a GitHub OAuth proxy. Do not put OAuth secrets in browser code or commit them to GitHub.
2. Configure Cloudflare Turnstile and server-side validation.
3. Create a Cloudflare D1 database and bind it to the comment API.
4. Add email verification using a transactional email provider; store credentials only as Cloudflare secrets.
5. Implement comment moderation, rate limits, reporting, and retention rules before enabling public submissions.

The public comment form is intentionally not enabled in this starter. Email verification and human checks must be enforced server-side before accepting comments.

## Community standard

TorahRoad welcomes sincere questions, respectful disagreement, and scripturally supported discussion. Harassment, hate speech, spam, commercial promotion, malicious links, and personal attacks are not permitted.
