# AkiliSanaa — Creative Studio Website

A dark, editorial Next.js homepage for AkiliSanaa, an independent creative studio from Nairobi, Kenya.

## Run locally

1. Install Node.js 20 or newer.
2. Open this folder in VS Code.
3. In the terminal run:

```bash
npm install
npm run dev
```

4. Visit http://localhost:3000

## Before publishing

- Replace the sample Unsplash images in `app/page.tsx` and `app/globals.css` with your own approved work.
- Update `hello@akilisanaa.com` to your real business email if needed.
- Update the Instagram link in the footer.
- Replace sample project entries with real projects and accurate descriptions. The current project entries are layout examples, not claims of completed client work.
- Update `metadataBase` in `app/layout.tsx` to your real domain.

## Deploy to Vercel

Push this folder to a GitHub repository, import the repository into Vercel, and deploy. No environment variables are required for this first homepage version.

## Notes

The homepage includes a mobile navigation menu, animated section reveals, a working project-category filter, anchor navigation, and email CTAs. Project cards currently link to the contact section; full project case-study pages and a CMS are the next build phase.
