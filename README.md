2027 DASHBOARD — PC + ANDROID CLOUD SYNC

1. Create a project at https://supabase.com/dashboard.
2. In Supabase SQL Editor, run all contents of supabase_setup.sql.
3. In Project Settings > API, copy Project URL and public anon/publishable key. Never use service_role or secret key in the website.
4. Publish index.html on GitHub Pages or another HTTPS static host.
5. Open website, unlock local dashboard, then Settings > PC & Android cloud synchronization. Paste URL/key and Save connection.
6. Create cloud account using email/password. Confirm email if requested, then sign in.
7. On the other device, open same site, enter same URL/key, and sign in with the same cloud account.

Sync is internet-dependent. The app keeps local browser data for offline viewing. Whole-dashboard snapshots use last-write-wins; avoid editing on both devices simultaneously. Sync offline changes after reconnecting and export JSON backups regularly. Local browser PIN is only a convenience lock; Supabase email/password is the cross-device account. Do not store highly sensitive medical identifiers or banking passwords. Supabase free tier limits are controlled by Supabase and may change.
