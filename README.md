# TRL Drones — Next.js + Tailwind Website

## Quick start

```bash
npm install
npm run dev
```

Open: http://localhost:3000

## Build / run

```bash
npm run build
npm run start
```

---

## Automatic LinkedIn loading (recommended approach)

LinkedIn does not provide a simple public feed for company posts, and scraping LinkedIn pages typically violates their Terms.
This project supports **compliant** automatic loading via:

### Option A (Recommended): RSS feed mirror
Set `LINKEDIN_RSS_URL` to a feed that mirrors your company posts.

Examples to produce the feed:
- Use Make.com / Zapier to pull your LinkedIn company posts and publish them into an RSS or JSON feed endpoint.
- Or run a tiny internal service that reads LinkedIn via official API (see Option B) and publishes RSS.

Create `.env.local`:

```bash
LINKEDIN_RSS_URL="https://your-domain.com/trl-drones-linkedin.rss"
```

### Option B: Official LinkedIn API (requires approved access)
If you have access to the LinkedIn Marketing Developer Platform, set:

```bash
LINKEDIN_ACCESS_TOKEN="YOUR_OAUTH_ACCESS_TOKEN"
LINKEDIN_ORG_ID="123456789"
```

The API route will attempt to read `ugcPosts` for your organization.
If permissions are missing / request fails, the site falls back to a curated list.

---

## Where to edit
- Homepage: `app/page.tsx`
- Case Studies: `app/case-studies/page.tsx`
- About: `app/about/page.tsx`
- LinkedIn feed route: `app/api/linkedin/route.ts`

## Replace placeholders
- Email/phone/LinkedIn URL in `components/footer.tsx`
- Google Maps query in `components/footer.tsx`
