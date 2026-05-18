# Supabase Setup

Run this in your Supabase **SQL Editor**:

```sql
CREATE TABLE saved_cities (
  id SERIAL PRIMARY KEY,
  city_name TEXT NOT NULL,
  country TEXT DEFAULT '',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

ALTER TABLE saved_cities ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Allow all" ON saved_cities FOR ALL USING (true) WITH CHECK (true);
```

Then copy your **Project URL** and **anon key** from Supabase → Settings → API into your `.env` file.
