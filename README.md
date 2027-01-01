# 🎲 Ladders & Ludo

A single-file browser board game combining **Snakes & Ladders** and **Ludo** on a wooden/royal-framed HTML5 canvas—complete with animated 3D dice, hopping tokens, synthesized Web Audio sound effects, configurable house rules, bot AI, pass-and-play, room chat, and voice chat.

## Highlights

- **Two Games in One**
  - **Snakes & Ladders:** Race to square 100 with optional exact/bounce/any-roll finish rules, bump-to-start, extra rolls on 6, and triple-6 penalties.
  - **Ludo:** Bring all 4 tokens home around the track with safe-star rules, captures, and configurable house rules.
- **Play Your Way**
  - **Pass-and-play** locally with friends or **against bots** at **Slow**, **Normal**, or **Fast** speeds.
  - **Online rooms** with 5-character join codes, shareable invites, in-game **room chat** (plus quick reactions), and **voice chat** toggle.
- **Tactile Canvas & Audio**
  - Multiple board themes (**Royal**, **Walnut**, **Emerald**, **Slate**) and color swatches (**Red**, **Green**, **Yellow**, **Blue**, **Purple**, **Pink**).
  - 3D-styled rolling dice, token hop animations, move history log, victory stats modal, and confetti.
  - Zero-asset **Web Audio API** sound synthesis (`SFX`) with mute support (`M`).
  - **Undo** support (when enabled in house rules) and keyboard shortcuts (`Space` to roll, `M` to mute).

## Project Structure

```text
ladders-and-ludo/
├── index.html      # Complete single-file game (HTML, CSS, rules, bot AI, canvas, audio, rooms)
└── README.md       # Project documentation
```

## Quick Start

1. Save your game file as `index.html` (or keep your existing filename).
2. Open it in a modern browser or serve it locally:

```bash
# Python
python3 -m http.server 8080

# Node (npx)
npx serve .
```

Then open `http://localhost:8080`.

## Hosting on GitHub Pages

1. Push `index.html` and `README.md` to a GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, pick your branch (e.g., `main`) and `/ (root)`.
4. Save and visit `https://<username>.github.io/<repo>/`.

> **Note on Online Play & Voice:** Sandboxed previews or `file://` URLs can restrict WebRTC/microphone permissions or external signaling. Host over `https://` (such as GitHub Pages) for reliable multiplayer and voice chat.

## Controls & Lobby Options

| Control | Where | What It Does |
| :--- | :--- | :--- |
| **Mode selector** | Lobby | Switch between **Snakes & Ladders** and **Ludo** |
| **Players & colors** | Lobby | Configure player count, names, bot/human slots, and token colors |
| **Bot speed** | Lobby | Adjust bot thinking and hop pacing (**Slow**, **Normal**, **Fast**) |
| **Board** | Lobby | Pick a visual theme (**Royal**, **Walnut**, **Emerald**, **Slate**) |
| **⚙ House rules** | Lobby | Customize finish rules, 6-roll behavior, re-rolls, bumps, and undo |
| **Create room / Join** | Lobby | Host a 5-character room code, share it, or join a friend's room |
| **Roll (Space)** | Game | Roll the 3D dice (or click the dice cube directly) |
| **↶ Undo / ⟲ Restart** | Game | Undo a move (if allowed) or restart the match |
| **🔊 Mute (M)** | Game | Toggle synthesized sound effects |
| **💬 Chat / 🎤 Voice** | Game | Open room chat with quick reactions or toggle voice chat |

## Customization Notes

Inside the `<script>` section of `index.html`, you can easily tune:

- **`THEMES`**: Board frame gradients, tile colors, and ink/label palettes.
- **`BOT` & `SPEEDS` & `HOP`**: Ludo heuristic weights (`escape`, `capture`, `home`, `safe`, `advance`, `danger`) and animation timings.
- **`SFX`**: Web Audio oscillators and filtered noise envelopes.
- **`RULES`**: Default house-rule toggles and options for `snl` and `ludo`.

## Known Limitations

- **Truncated snippet check:** Make sure your saved `index.html` includes the complete closing script and room/networking implementation (if you pasted from a truncated snippet, finish the remaining `RULES` / networking code before publishing).
- **Reduced motion:** Respects `prefers-reduced-motion` for key lobby animations.

## Roadmap Ideas

- [ ] Persist favorite theme, sound mute, and player name in `localStorage`
- [ ] Add spectator mode or reconnect grace periods for online rooms
- [ ] Add custom snake/ladder presets for Snakes & Ladders

## License

Add a license file (for example, **MIT**) to your repository to clarify reuse and contribution terms.
