# Notes App

A simple public notes app built with plain HTML/CSS and Supabase.

## Features

- Write, view, and delete notes
- No login required — fully public
- No build step — single HTML file

## Setup

### 1. Supabase Table

Run this in your Supabase SQL editor:

```sql
create table tbl_notes (
  id uuid primary key default gen_random_uuid(),
  content text not null,
  created_at timestamptz default now()
);

alter table tbl_notes enable row level security;
create policy "Public read"   on tbl_notes for select using (true);
create policy "Public insert" on tbl_notes for insert with check (true);
create policy "Public delete" on tbl_notes for delete using (true);
```

### 2. Add Credentials

In `index.html`, replace the placeholders:

```js
const SUPABASE_URL = 'https://your-project.supabase.co'
const SUPABASE_KEY = 'your-anon-key'
```

Find these in your Supabase dashboard under **Settings → API**.

### 3. Deploy to GitHub Pages

1. Create a new GitHub repository
2. Push `index.html` to the `main` branch
3. Go to **Settings → Pages → Deploy from branch → main / root**
4. Your app will be live at `https://<username>.github.io/<repo>/`

## Security Notes

- The anon key is safe to expose in frontend code — it is designed to be public
- RLS (Row Level Security) is enabled on `tbl_notes` with explicit public policies
- All other tables in your Supabase project should have RLS **enabled** with **no public policies** to prevent unauthorized access

To verify, run in Supabase SQL editor:

```sql
select tablename, rowsecurity
from pg_tables
where schemaname = 'public';
```

Any table with `rowsecurity = false` is accessible via the anon key.
