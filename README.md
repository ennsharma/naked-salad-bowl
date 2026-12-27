# Naked Salad Bowl

A Fishbowl-style party game. Players join a room with a 4-letter code on their own phones, write chits, and play rounds of Taboo, Charades and One Word.

Live at https://bowl.kashio.dev

The whole game is a single `index.html` (vanilla JS). Rooms sync through Supabase Realtime (`nsb_rooms` table), and finished games are recorded in `nsb_games`. The Supabase key in the page is the public publishable (anon) key, which is safe to ship to browsers; access is governed by row-level security.

Deployed on Vercel as a static site.
