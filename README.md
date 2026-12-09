# COM-FSM Secret Santa 2026 🎄

A student Christmas letter website hosted with GitHub Pages.

## Website
https://islandmonkey691.github.io/COM-FSM-Secret-Santa-2026/

## Features
- Student account sign-up and login
- Student directory and recipient selection
- Private mailbox: recipients can see who sent their letter
- Optional public sharing
- Public Christmas Wishes Wall with envelope-style cards
- Public posts show only “From: Secret Santa” and “To: Secret Friend”; names and account details are not displayed

## Hosting and data
- Frontend: GitHub Pages (main branch, root folder)
- Authentication and database: Supabase
- Never put a Supabase service-role key or other server secret in this public repository. The frontend uses only the publishable key.

## Deploy
GitHub Pages should be configured under Settings → Pages → Deploy from a branch → main → /(root). Changes committed to index.html publish automatically after GitHub Pages finishes its build.
