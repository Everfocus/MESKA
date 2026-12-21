# Flowlane Kanban

The existing Kanban interface is served as a small static web app and stores each signed-in user's complete workspace in the MESKA Supabase project. Refreshes load the saved workspace. Realtime updates synchronize changes across open tabs.

## Run locally

Requires Node.js 20 or later.

```sh
npm start
```

Open `http://localhost:5173`.

## Supabase setup

The app is connected to project `MESKA` (`fxqbrrghypwalshdmbdc`) with its public publishable key. The key is intended for browser use; the `kanban_snapshots` table has row-level security so signed-in users can only access their own row. The table is included in the Supabase Realtime publication.

On first use, create an account with your email and a password of at least eight characters. If email confirmation is enabled for the project, confirm the message and then sign in. Add the app origin under **Authentication → URL Configuration → Redirect URLs** in the Supabase dashboard. For local use, add `http://localhost:5173`; for Vercel, add the project domain and its preview domain pattern.

## Data model

`public.kanban_snapshots` stores one JSONB snapshot per Supabase Auth user. This keeps boards, columns, tasks, checklists, comments, attachments, theme, and activity together using the data shape already used by the app.

## Vercel

The Vercel app entry point is `index.html`, which redirects `/` to `kanban.html`. Deploy the repository root with no build command and leave the Vercel project's existing SSO protection enabled.

