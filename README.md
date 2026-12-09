# Digital Jukebox

A jukebox web app for bars and cafes. Patrons scan a QR code, search songs, and request them into a live queue

## Prerequisites

- [uv](https://docs.astral.sh/uv/). It installs the right Python version and every dependency the project uses
- A Spotify Premium subscription, plus an app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) for the client ID and secret (only needed for real playback, see `MUSIC_PROVIDER` below)

## 1. Get the code and install

```powershell
git clone https://github.com/isaac-vaughn1/digital-jukebox.git
cd digital-jukebox
uv sync
```

## 2. Configure

Copy `.env.example` to `.env`, then make a secret key for signing login tokens:

```powershell
uv run python -c "import secrets; print(secrets.token_hex(32))"
```

Fill in `.env`:

```ini
JUKEBOX_SECRET_KEY=<paste the output above>
SPOTIPY_CLIENT_ID=<client ID from your Spotify app>
SPOTIPY_CLIENT_SECRET=<client secret from your Spotify app>
SPOTIPY_REDIRECT_URI=http://127.0.0.1:8000/spotify/callback
MUSIC_PROVIDER=spotify
```

Add the same redirect URI to your app in the Spotify Developer Dashboard. Set `MUSIC_PROVIDER=fake` to use a built-in fake catalog instead, which needs no Spotify account

## 3. Database

SQLite needs no extra setup. `jukebox.db` is created in the project root the first time the server starts, using `database/schema.sql` plus the demo logins in `database/seed.sql`

**Reset:** stop the server, delete `jukebox.db`, and start the server again. Do this after any change to `schema.sql`

To browse the data, open `jukebox.db` with the SQLite Viewer extension in VS Code or with DB Browser for SQLite

## 4. Run the tests

```powershell
uv run pytest
```

## 5. Run the backend

```powershell
uv run fastapi dev src/capstone_digital_jukebox/main.py
```

Open http://127.0.0.1:8000/docs to try all the endpoints

## 6. Run the frontend

Keep the backend running, then in a second terminal:

```powershell
uv run python -m http.server 5500 --directory frontend
```

Open http://127.0.0.1:5500 in a browser

## Try it on a phone

1. Start the backend with an extra flag so other devices can reach it: `uv run fastapi dev src/capstone_digital_jukebox/main.py --host 0.0.0.0`. The `http.server` command already listens on every address
2. Allow the Windows firewall prompt for private networks
3. Find this computer's IPv4 address with `ipconfig` and open `http://<your-PC-IPv4>:5500`, not 127.0.0.1, so the QR code points at your computer
4. Scan the QR code with a phone on the same Wi-Fi or hotspot

## Sample credentials

Every password is `password`

| Username | Role | Notes |
|---|---|---|
| demo_admin | Admin | approves venues |
| demo_owner | Venue owner | owns **Demo Bar** (venue_id `1`), already approved |
| demo_fan | Registered patron | |
