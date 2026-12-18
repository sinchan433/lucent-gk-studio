# General Studies Studio (6,158 PYQs + 665 High-Res Mind Maps)

Self-contained General Studies revision & CBT practice web app with 6,158 structured SSC GS questions, 665 high-resolution mind map pages across 6 books, two-way Question ↔ Mind Map navigation, Light/Dark theme, pen annotations, and delta-only Supabase cloud sync.

## Live Hosting on GitHub Pages
1. Upload `index.html` and the entire `mindmaps/` folder to a GitHub repository (use **GitHub Desktop** or Git CLI since the `mindmaps/` folder contains 665 WebP images).
2. In your GitHub repo, go to **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `/root`)** and click **Save**.
3. Open `https://<your-username>.github.io/<your-repo-name>/` on your laptop, tablet, or phone!

## Supabase Cloud Sync Table Setup
Run this once in your Supabase **SQL Editor** if you haven't created `studio_snapshots` yet:

```sql
create table if not exists public.studio_snapshots (
  id text primary key,
  bundle jsonb not null,
  updated_at timestamptz default now()
);

alter table public.studio_snapshots enable row level security;

create policy "Allow public read/write for personal studio"
  on public.studio_snapshots
  for all
  using (true)
  with check (true);
```
