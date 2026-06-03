# jakesadie.com

Personal homepage and project launcher for Jake Sadie.

## Repo Shape

This repo is intentionally small and static. It should own the apex domain,
`jakesadie.com`, while larger web apps live in their own repos and deploy to
their own subdomains.

Current intended project map:

- `jakesadie.com` -> this homepage
- `challenge.jakesadie.com` -> Daily Challenge Tracker

Separate repos are a common approach when apps have different dependencies,
databases, secrets, release cycles, or collaborators. A monorepo is also valid
once projects share enough code or infrastructure to justify the coupling.

## Deploying

This site has no build step. Any static host can serve the files from the repo
root.

Recommended Vercel setup:

1. Create or connect a Vercel project for this repo.
2. Set the project framework preset to `Other`.
3. Leave build and output settings empty.
4. Assign `jakesadie.com` and `www.jakesadie.com` to this project.
5. Move the Daily Challenge Tracker Vercel project to `challenge.jakesadie.com`.
6. In the tracker project's environment variables, set:

   ```text
   NEXT_PUBLIC_SITE_URL=https://challenge.jakesadie.com
   ```

7. In Supabase Auth URL settings for the tracker, add:

   ```text
   https://challenge.jakesadie.com
   https://challenge.jakesadie.com/**
   ```

## Local Preview

Open `index.html` directly in a browser, or serve the folder with any static
file server.
