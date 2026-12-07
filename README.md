# Checkers

Two-player checkers in the browser, played on one shared screen.

Stack: Java 21 + Spring Boot · MySQL 8 · React + Vite · Docker · Kubernetes

## Run it

Requires [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
docker compose up --build
```

Open http://localhost:8080.

To run on Kubernetes instead:
```bash
docker compose build
kubectl apply -f k8s/
```
Open http://localhost:30080.

## How to play

- Click Play. Dark moves first. Click a highlighted piece, then a green dot.
- Captures are mandatory, and multi-jumps are allowed.
- Reaching the far row makes a king, which can move backward.
- A player wins when the opponent has no pieces or moves.

## How it works

```
Browser (React) → nginx → Spring Boot → MySQL
```

The frontend sends a move. The backend checks it against the rules, saves it, and returns the new board and the next legal moves.

## Time spent

| Part | Time |
|---|---|
| Planning |10m|
| Backend | 1.5 hrs |
| Frontend | 40m |
| Docker, Kubernetes | 20m |
| Total | 2 hrs 40m |

## Decisions

- **The server owns the rules.** All the checkers logic is in the Java backend. Every time the game state changes, the backend sends back the list of legal moves, and the frontend just highlights those and submits whichever one the player picks. I liked having the rules in one place, since that way the frontend and backend can't disagree and nobody can submit an illegal move.
- **A multi-jump counts as one move.** A move is the whole path the piece takes, so a double or triple jump gets checked and saved as one turn. In the UI you click each landing square, and once the path is complete, it gets sent.
- **Kept storage simple.** The board is stored as a 64-character string in MySQL, and each move goes into a history table. I went with plain SQL (JdbcTemplate) instead of an ORM because the data is small and I wanted it easy to read.
- **Core game first.** I'd rather have a game that plays correctly and is easy to use than a bunch of half-finished features, so that's where most of my time went.

## Trade-offs

- **Local multiplayer only.** It's two players on one screen, with no accounts or online play. That keeps the scope small, but you can't play someone remotely.
- **Server round trip on every move.** The frontend waits for the server after each move instead of updating instantly. It's slightly slower, but the server is always the source of truth.
- **Board stored as a string.** It's simple and compact, but it's harder to query individual pieces in SQL.

## What I'd do next

- **AI opponent:** a computer player using minimax with alpha-beta pruning, for single-player games.
- **Online play:** two players in separate browsers, with WebSockets pushing moves live.
- **Undo and replay:** take back a move, and step through past games from the saved move history.
- **More tests:** API integration tests against a real MySQL database, plus frontend tests for the board interactions.



## AI usage

Used Claude for assistance. Transcripts are in [`transcripts/`](transcripts/).
