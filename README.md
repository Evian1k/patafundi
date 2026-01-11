# PataFundi

PataFundi — a service marketplace built with Next.js (app dir), TypeScript, Tailwind, and Supabase.

Quick start

1. Copy environment variables into a `.env.local` file at the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
```

2. Install and run:

```powershell
npm install
npm run dev
```

3. Run the SQL in `supabase/schema.sql` (and `supabase/rls.sql`) in your Supabase project's SQL editor to create tables and sample data.

Notes

- Auth uses Supabase Auth. The app sets a simple `pata_role` httpOnly cookie after login to enable lightweight middleware checks.
- For production you should secure cookies, rotate service role keys, and tighten RLS policies.

Quick checklist

- Install dependencies: `npm install`
- Create `.env.local` from `.env.example` and fill with Supabase keys
- Run SQL scripts in Supabase SQL editor: `supabase/schema.sql` then `supabase/rls.sql`
- Start dev server:

```powershell
$env:NEXT_FORCE_NO_TURBOPACK=1; npm run dev
```

If you prefer Turbopack, omit the environment variable; on some Windows setups Turbopack can panic — using the env var forces Next to use webpack which is more stable here.

Security & production notes

- RLS policies in `supabase/rls.sql` are intentionally permissive for a demo; please harden them for production.
- Use server-side verification for sensitive operations and avoid exposing service role key to the browser.
This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
