# CONQUER — World Strategy

A browser-based strategy game prototype. The current build includes a selectable world map, territory ownership, treasury/influence/research, region development, influence actions, neutral expansion, event feed and a responsive interface.

## Run locally
Open `index.html` in a browser. For best results, use GitHub Pages or another static host.

## Publish with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then Save.
4. Wait for the Pages URL to appear on the same screen.

## Enable online rooms (Supabase Realtime)
This prototype connects players using Supabase Realtime Broadcast and Presence. No database table is required for this first version.

1. Create a free project at https://supabase.com/.
2. Open **Project Settings → API** and copy the Project URL and public **anon** / **publishable** client key.
3. Make sure Realtime is enabled for your project.
4. Open the published game, choose **MULTIPLAYER**, and enter your player name, room code, Project URL and public client key.
5. Give friends the same game URL and room code. Everyone must use the same Supabase project URL and public key.

**Security:** only use the public anon/publishable key in the browser. Never paste a Supabase `service_role` or secret key into this game or a public repository.

## Current prototype limitations
- This is an early playable prototype, not a finished commercial-scale strategy game.
- Multiplayer uses Realtime presence and broadcast. This first version shares live state but does not yet have authoritative server validation, matchmaking, anti-cheat, persistent saves, or reconnect recovery.
- The map is a stylized strategic world map, not a geographic GIS map.
- The "Speed up" button advances the economy cycle; this is not yet a continuously simulated real-time world clock.

## Next development milestones
1. Add server-authoritative game state and persistent rooms.
2. Add proper lobby/host controls, team selection and reconnect support.
3. Expand the map and add diplomacy, trade and balanced victory conditions.
4. Add sound, animations, richer map visuals and mobile polish.
