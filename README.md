# BotArena

A replayable duel arena for autonomous bots: sealed-bid delivery orders,
deterministic replays, a round-robin leaderboard and bot version comparison.
Static files only — no network request, no build step.

## Open the app

Open `game/index.html` in desktop Chrome (double-click it, or serve the folder).
Everything runs offline from its own files.

## Rules

- A duel has exactly **30 delivery orders**. Each order needs **1–5 capacity
  units** and pays at most **8–28 points** (the price ceiling).
- Each bot starts each playing with **24 capacity units**. Cost is
  **3 points per capacity unit**.
- On every order both bots see the order size, the ceiling and their own
  remaining capacity, and submit one hidden integer bid or pass.
- A bid is valid only if it is **above cost**, **not above the ceiling**, and
  the bot has enough capacity left.
- The **lowest valid bid** wins. On equal bids the fixed seat priority
  decides: **Seat A** (shown in the app header). If no valid bid is made, the
  order goes to nobody.
- The winner spends the capacity and earns **bid − cost**.
- Every order sequence is played **twice with the seats swapped** (each bot
  starts each playing with 24 capacity). The higher total score wins the
  duel; equal totals are a draw.
- Same seed + same two bots always produce exactly the same duel log. The
  seed and a short hash of the duel log are shown on the Arena and Replay
  screens.

## Screens

1. **Arena / live duel** — choose bot A, bot B and a seed; play order by
   order with both bids, the winner, capacity left and running score;
   play, pause, step forward and back.
2. **Replay** — open any finished duel from its seed and step through every
   order, with a plain-language explanation of why each order was won or lost.
3. **Leaderboard** — round-robin of all built-in bots (each pair, both seat
   orders), wins/draws/losses, league points (3 per win, 1 per draw) and
   average score.
4. **Version comparison** — run bot version X and version Y against the same
   three opponents on the same seeds; see the difference and every order
   where the result changed.
5. **Developer** — the bot interface, plus JSON export and import of a full
   duel log (importing opens the log in Replay).

## Bot interface

A bot is a JavaScript object with a `bid(state)` function. It receives only
the visible state and returns an integer bid, or `null` to pass:

```js
const MyBot = {
  desc: "What it does",
  bid(state) {
    // state = { order: { n, size, cap }, cost, capacity,
    //           ordersLeft, score, oppScore, seat, seed }
    const bid = state.cost + 2;
    return bid <= state.order.cap ? bid : null; // null = pass
  }
};
```

`order.cap` is the price ceiling, `cost` is `3 * order.size`, `capacity` is
your remaining capacity, `seat` is `"A"` or `"B"`.

## Add a bot

Add your bot to the `BOTS` object in `game/index.html` (next to `Sprint`,
`Margin`, `Tactics`, `SeededRandom`), then pick it in the Arena. Keep it
deterministic: derive any pseudo-randomness from `state.seed` (see
`SeededRandom`), never from `Math.random()` or the clock, or replays will
not reproduce.

Built-in bots: **Sprint** (bids cost+1 to win volume), **Margin** (bids near
the ceiling), **Tactics** (adapts to remaining capacity and orders left),
**SeededRandom** (seeded pseudo-random margin), plus **Tactics v1 / v2** for
version comparison.

## Build / hand in (make.fun kit)

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to `/output` and writes `/output/dossier.json` with the
vendored make.fun library (`vendor/makefun-game.ts`, copied byte-for-byte
from the kit starter):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
