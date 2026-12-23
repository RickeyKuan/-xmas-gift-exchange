# Christmas Gift Exchange

A mobile-friendly Christmas gift exchange game in Traditional Chinese.

## Features
- Create a room and share its room code.
- Register participants and their gifts.
- Generate Zhuyin initials for gift clues (via pinyin-pro).
- Randomize the picking order.
- Host-assisted guessing and scoring.
- Leaderboard and final winner reveal.
- MQTT-based live room synchronization.

## Run locally
Open `index.html` in a modern browser, or serve this directory with any static web server.

## Deploy
This is a static site and can be deployed directly to Vercel. No build command is required; set the output directory to `.`.

## Important synchronization note
The demo uses the public EMQX MQTT WebSocket broker and public room topics. Room codes are not access controls. Do not enter personal or sensitive information. For a production/private event, replace this transport with an authenticated backend (for example, Supabase Realtime with row-level security).

## Host workflow
1. Open **主持人設定** and create a room.
2. Share the room code with participants.
3. Participants join and register a gift.
4. Host draws the order and starts each round.
5. Host confirms scores and reveals the winner.
