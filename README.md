# America Unfiltered — review-saving version (GitHub Pages + Supabase Free)

A single self-contained static site: `index.html`. It runs entirely in the browser —
no server, no build step. It talks directly to Supabase with the **publishable**
(client) key only. There is no service_role key anywhere in this project, by design.

## Live site
- Free domain: https://americaunfiltered.dpdns.org/
- GitHub Pages fallback: https://ac7745.github.io/America-Unfiltered-/
- Repo: `AC7745/America-Unfiltered-`, branch `main`

## What it does
- Searches landlords by name / company / address / city; sorts worst-rated,
  highest-rated, most-reviewed, newest.
- Aggregates landlord profiles from approved reviews: average overall + category
  averages (maintenance, communication, privacy, deposit fairness, value),
  review count, % who would rent again.
- "Write a review" form: landlord, company, address, city, overall + 5 category
  stars, headline, story, pros/cons, issue tags, rent, tenancy dates,
  would-rent-again, anonymous by default. On submit it inserts the landlord
  if not present (by name + city), then inserts the review with
  `status = 'approved'`, and shows "Saved to the public database — everyone
  sees this review".
- Photos (optional, up to 8, 10 MB each) upload to the public `review-media`
  storage bucket, with a preview in the form. URLs are recorded in
  `review_media` when that table exists; photo upload failure never blocks
  saving the review itself.
- Helpful button: inserts into `votes` with a `localStorage` voter key
  (once per person), then increments `helpful_count`.
- Report button: inserts into `reports` with a reason + details.
- Starts empty honestly: with no approved reviews it says
  "No reviews yet — be the first." If Supabase is unreachable or the tables
  aren't ready, it shows a clear "database isn't reachable yet" message and
  the form refuses to pretend a review was saved.

## Supabase setup (project: america-unfiltered)
- Project URL: https://ywtjrxenewglaxihsjdo.supabase.co
- Tables: `landlords`, `reviews`, `votes` (unique on review_id + voter_key),
  `reports`. Optional: `review_media` (review_id, url, caption).
- RLS: public read of approved reviews; public insert of reviews / landlords /
  votes / reports; public update of `helpful_count` only.
- Storage bucket: `review-media`, public.
- Only the publishable key is embedded in `index.html`. Never add the
  service_role key to a static site — anyone could read it.

## Deploy
Copy `index.html` to the repo root as `index.html` (replacing the preview),
commit to `main`, and GitHub Pages serves it at the custom domain
`americaunfiltered.dpdns.org` (already configured, HTTPS enforced).

## Supabase Free limits — know them before launch
- Database: 500 MB
- Storage: 1 GB total, 5 GB egress
- Project **pauses after 1 week idle** (no traffic) — it can be resumed from
  the Supabase dashboard, but the site will show the "database isn't
  reachable" message while paused.
- No backups on Free, 50 MB max file upload (the site caps photos at 10 MB).
- For a real public launch, upgrade to Supabase Pro ($25/mo) for backups,
  no pausing, and more storage — plus Vercel Pro if the site outgrows
  GitHub Pages.
