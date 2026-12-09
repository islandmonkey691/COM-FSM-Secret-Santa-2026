# Island Christmas Secret Santa 2026 🎄

A festive public Christmas letter wall for the island community.

## Website
https://islandmonkey691.github.io/COM-FSM-Secret-Santa-2026/

## How it works
- No login or account creation is required.
- Students and staff enter their name, the recipient's name, a title, and their Christmas message.
- The public wall displays sealed envelopes with the recipient's name and “From: Secret Santa.”
- Letters cannot be opened until Christmas Eve: December 24, 2026 (Pohnpei time).
- Senders may optionally choose to reveal their name publicly when the card opens. If they do not opt in, the sender remains “Secret Santa.”
- The envelope listing is public; letter contents and any opted-in sender-name reveal are available only through the post-unlock view.

## Hosting and data
- Frontend: GitHub Pages (main branch, root folder).
- Database: Supabase.
- The browser uses the Supabase publishable key only. Never place a Supabase service-role key or other server secret in this public repository.
- The database keeps sender names and letter contents out of the public envelope listing until the unlock date.

## Deploy
GitHub Pages is enabled for this repository. Changes committed to index.html publish automatically after GitHub Pages finishes its build.
