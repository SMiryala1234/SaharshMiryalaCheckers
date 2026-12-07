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

- **The server owns the rules.** All checkers logic lives in the Java backend. With every game state, it sends the list of legal moves, and the frontend only highlights and submits those. The rules live in one place, can't get out of sync, and can't be bypassed by sending an illegal move.
- **A multi-jump is one move.** A move is the full path of squares the piece visits, so a multi-jump is validated and saved as a single turn. In the UI, the player clicks each landing square in order before it's sent.
- **Simple storage.** The board is saved as a 64-character string in MySQL, with each move in a history table. I used plain SQL through JdbcTemplate instead of an ORM, to keep the data layer small and easy to follow.
- **Core game first.** I put the time into a correct, tested game and a clean UI rather than extra features.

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
