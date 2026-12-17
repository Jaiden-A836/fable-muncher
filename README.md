# Fable Muncher

Fable Muncher is a maze chase with Step by Step movement, Ambushers as hazards and Dot Clear rules. It gets harder as you play, keeps your best score and has sound synthesized in code. Rust, browser window; covered by tests, no extra dependencies.

**Works on:** Linux only. **Edition:** Rust, browser window.

## How it plays

| Part | Choice | What it does |
| --- | --- | --- |
| Movement | Step by Step | One cell for each key press |
| Rules | Dot Clear | Eat every dot to reach the next maze |
| Hazards | Ambushers | Ghosts that try to cut you off |
| Look | Neon Glow | Glowing vector shapes on a dark board |
| Theme | Cyber Mint | Accent colour #0FFFD3 |

Eat every dot and keep away from the ghosts. You have three lives. The field is 22 by 12 cells. The game gets faster with every
level, your best score is kept in the browser, and a game ends when you lose or after at most
634 ticks. Games are deterministic: the same `--seed` always plays out the same way.
All sounds and the music are synthesized by the program at start-up; no audio files are shipped.

## Play

You need [Rust](https://rustup.rs). Then, in this folder:

```bash
cargo run --release
```

Your browser opens the game. Arrow keys or W A S D to steer. Your hero keeps moving until it hits a wall. Press `Space` to pause and `M` to
mute. On-screen buttons work too. If the browser does not open, copy the address printed in the
terminal. Press `Ctrl+C` in the terminal to quit.

Options: `--seed N` replays a game, `--port N` fixes the port, `--no-open` only prints the address,
`--smoke` runs a quick self check and prints a JSON summary.

The window listens on `127.0.0.1` only and every request needs a random token printed in the address.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

## License

MIT, see [LICENSE](LICENSE).
