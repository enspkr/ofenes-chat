# ofenes-chat

A self-hosted, Discord-like hangout for a group of friends: rooms with text chat, peer-to-peer video and voice calls, screen sharing, synced YouTube watching, and a multiplayer guess-the-song game. Go backend, React and TypeScript frontend.

It ran at ofenes.com and was where my friends and I talked until mid-2026. Keeping peer-to-peer calls working through new browser versions, DNS changes and other moving parts turned into constant maintenance, so it is retired now. ofenes.com hosts a different project today.

**Status:** retired, kept as a portfolio project. Not maintained.

## Why 2.0

This is the second version of ofenes, which is why it was called ofenes 2.0 during development.

1. **The original** was written in plain HTML and JavaScript.
2. **A first rewrite** in Python and Django, which a friend and I tried, was dropped in favour of the current stack.
3. **ofenes 2.0**, this repository, is the rewrite on the current stack: Go on the backend, React and TypeScript on the frontend.

## Features

- **Accounts:** register and log in with a username and password (bcrypt hashes, JWT sessions), plus a profile and saved preferences.
- **Rooms:** public, private and direct rooms that you can create, join, leave and manage, with a member list. Messages are stored per room.
- **Text chat:** real-time over WebSocket, with system messages and a resizable chat panel.
- **Video and voice calls:** peer-to-peer over WebRTC. The server only relays signaling (offers, answers, ICE candidates); media flows directly between browsers.
- **Screen sharing:** with audio, and a quality picker (720p, 1080p, 1440p).
- **Per-person volume:** each person's mic and screen audio goes through its own Web Audio gain node, so you can turn one friend down, plus a deafen switch.
- **Watch together:** play, pause, seek and load stay in sync for everyone in the room. Late joiners get the current state.
- **Guess the song:** the host picks an artist or a genre, then everyone hears a clip from somewhere between 20 and 80 seconds into a track and has 30 seconds to pick the right title from the options. Up to 10 rounds; 100 points for a correct answer plus up to 50 for speed. Tracks come from the YouTube Data API.
- **Themes:** light and dark, with accent colour presets.

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Go 1.24, standard library `net/http` routing, gorilla/websocket |
| Auth | golang-jwt (HS256), bcrypt |
| Database | PostgreSQL 16 via pgx, embedded SQL migrations that run on startup |
| Frontend | React 19, TypeScript 5.7, Vite 6, Tailwind CSS v4, react-player |
| Real-time | WebSocket hub for chat, sync, game state and WebRTC signaling |
| Calls | WebRTC with public STUN servers (no TURN) |
| Deploy | Docker, Nginx reverse proxy, Let's Encrypt, shell deploy scripts |

## How it works

```
Browser (React)
   |-- REST /api/*   -->  Go handlers  -->  repositories  -->  PostgreSQL
   |-- WebSocket /ws -->  Hub (one goroutine routes every message)
   |                       |-- chat and system messages -> everyone in the room
   |                       |-- video_sync               -> room, last state kept for late joiners
   |                       |-- game                     -> game manager, round timers, scores
   |                       '-- webrtc                   -> only the target user (signaling)
   '-- WebRTC  <-------------------------------------->  other browsers (audio, video, screen)
```

- Each WebSocket connection has a read goroutine and a write goroutine with ping/pong keepalive. Outgoing messages are batched with newline separators.
- The JWT is passed as `?token=` on the WebSocket URL, because browsers cannot set headers on the upgrade request, and it is checked before the upgrade.
- Screen video swaps into the camera's sender with `replaceTrack` (no renegotiation); screen audio is added as a new track, which triggers renegotiation.
- Repositories are interfaces, with PostgreSQL implementations for users, rooms, messages, media sessions and shared files.

## Project structure

```
cmd/server/             entry point: config, database, migrations, HTTP server
internal/
  app/                  dependency container
  auth/                 JWT and bcrypt
  config/               environment config
  database/             PostgreSQL pool and embedded migrations
  game/                 guess-the-song sessions
  handler/              REST handlers (auth, users, rooms, messages, media, game)
  middleware/           auth, CORS, request logging
  models/               shared types
  repository/           repository interfaces and PostgreSQL implementations
  router/               routes
  ws/                   WebSocket hub, clients, game rounds
pkg/response/           JSON response helper
frontend/src/
  components/           Login, Chat, MediaPanel, VideoTile, VideoPlayer, GamePanel
  hooks/                useAuth, useWebSocket, useWebRTC, useVideoSync, useGame, useTheme
  types/                TypeScript mirrors of the Go models
nginx/                  Nginx site template
scripts/                server setup and deploy scripts
```

## Running it locally

You need Go 1.24+, Node.js 20+ and Docker (for PostgreSQL).

```bash
docker compose up -d postgres # database on :5432
go mod download
cd frontend && npm install && cd ..
make dev                      # backend on :8080, frontend on :5173
```

Open http://localhost:5173. The Vite dev server proxies `/api` and `/ws` to the backend. Migrations run automatically when the backend starts.

The backend reads its settings from environment variables, and the defaults work for local development. `.env.example` lists them all; it is the template for the `.env.production` file that the deploy script reads on the server. The guess-the-song game needs `YOUTUBE_API_KEY` set (YouTube Data API v3, free quota). Everything else works without it.

`docker compose up --build` runs the database, backend and frontend together instead.

## Deploying

The production setup was a single Linux server: Nginx serves the built frontend and proxies `/api` and `/ws` to the Go backend in Docker, with PostgreSQL alongside it and certificates from Let's Encrypt. `scripts/setup-server.sh` prepares a fresh server and `scripts/deploy.sh <domain>` builds and deploys. [SERVER.md](SERVER.md) covers the details.

## Known limitations

- **No TURN server:** calls can fail behind strict NATs and firewalls, because only STUN is used.
- **Single process:** the WebSocket hub lives in memory, so the backend cannot scale across several instances.
- **No automated tests.**
- **Permissive WebSocket origin check:** any origin can open the socket (the JWT is still required).

[guide.md](guide.md) has deeper notes on the WebRTC and audio design. It was written before PostgreSQL, rooms and the game were added, so parts of it are out of date.

## Author

Built by [Enes Peker](https://whoisenes.com).
