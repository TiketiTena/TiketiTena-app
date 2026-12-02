# TiketiTena — Supabase + Cloudflare Pages MVP

Hili ni toleo la mwanzo la frontend tuli (static) kwa GitHub + Cloudflare Pages na Supabase Auth/Postgres.

## Muhimu kabla ya kutumia
1. Fungua `public/index.html` na ujaze `SUPABASE_URL` na `SUPABASE_ANON_KEY` kwa Project URL na anon/publishable key kutoka Supabase Project Settings → API.
2. Usitumie `service_role` key kwenye browser.
3. SQL ya awali ya Supabase lazima iwe na columns hizi kwenye `public.tickets`: `seller_id`, `from_station`, `to_station`, `travel_date`, `departure_time`, `train_service`, `seat_class`, `price`, `notes`, `status`, `created_at`. `profiles` na `ticket_orders` ni sehemu ya schema ya awali.
4. Ikiwa majina ya columns kwenye database yako ni tofauti, rekebisha SQL au frontend kabla ya deployment.

## Uwezo uliopo kwenye frontend hii
- Usajili na login kupitia Supabase Auth (email/password).
- Kusoma tiketi zilizo na status `listed`.
- Kutuma tangazo kama `draft` kwa mtumiaji aliyeingia.
- Hakuna malipo, escrow, uthibitisho wa TRC, QR/tiketi mpya au NIDA verification.

## Deployment
- Upload yaliyomo ndani ya folder `public` kwenye GitHub repository, au upload `public/index.html` kama faili la `index.html` kwenye root ya repository.
- Cloudflare Pages: Connect to Git → chagua repository → Framework preset `None`; Build command acha tupu; Build output directory `public` (ikiwa unatumia folder hili).
- Weka Supabase Site URL na Redirect URLs baada ya kupata Cloudflare Pages URL.

## Usalama
RLS lazima ibaki imewashwa. `anon/publishable` key pekee ndiyo inayoruhusiwa kwenye browser; usiweke database password au `service_role` key kwenye GitHub. Kabla ya production, hakiki sera za RLS, uthibitisho wa akaunti, faragha, na ruhusa za TRC/payment provider.
