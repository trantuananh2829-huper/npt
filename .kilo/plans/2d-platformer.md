# Plan: 2D Platformer with Attack Combo and Enemy

## Goal
A playable 2D platform game: player moves/jumps, performs a basic multi-hit attack combo, and fights one enemy with contact damage and health.

## Decisions
- **Stack:** HTML5 Canvas + vanilla JavaScript, single `index.html` with embedded CSS/JS (no dependencies, no build step).
- **Graphics:** Colored rectangles for player/enemy/platforms (no external image assets).
- **Controls:** Arrow keys / WASD to move and jump, `Z` (or `J`) to attack.
- **Combat:**
  - Combo: up to 3 hits within ~400 ms window; missing the window resets to hit 1.
  - Each hit spawns a short-lived AABB hitbox in front of the player.
  - Enemy takes damage on hitbox overlap, flashes on hit, dies after 3 hits.
  - Enemy deals contact damage to player (cooldown so damage isn't frame-spammed).
  - Player has 3 HP; game over at 0 HP; win when enemy dies.
- **Physics:** Simple AABB collision vs platforms, gravity, jump (single jump), floor friction.
- **AI:** Enemy patrols between two points; chases player when within range; returns to patrol when player leaves range.
- **UI:** Health bars above player and enemy, "GAME OVER" / "YOU WIN" overlay, restart prompt.

## Files to create
1. `index.html` — canvas shell + embedded CSS + `game.js` module (or inline `<script>`).
2. `.kilo/plans/2d-platformer.md` — this plan (no further plan files).

## Implementation tasks
1. Scaffold `index.html`: full-screen canvas, CSS reset, UI overlays hidden by default.
2. Game loop with `requestAnimationFrame`, fixed delta-time step, input state map.
3. Entity base class (position, velocity, AABB, draw) and platform list.
4. Player: movement, jump, gravity, attack state machine with combo timer and hitboxes.
5. Enemy: patrol/chase AI, contact damage with cooldown, health, death.
6. Collision resolution: player/enemy vs platforms; hitbox vs enemy; player vs enemy contact.
7. Health bars, damage flash, game-over/win overlays, restart binding.
8. Playtest manually: combo timing, enemy chase, landing on platforms, win/loss.

## Validation
- Open `index.html` in a browser; confirm canvas renders, player moves/jumps, attack chains 3 hits, enemy dies after 3 hits, player dies after 3 contacts, overlays show correctly.
- No console errors; no external network requests.

## Open questions (defaults chosen; confirm if you want changes)
- Single-file `index.html` vs split `game.js`/`style.css`? → single file recommended.
- Attack key `Z` vs `J`/`Space`? → `Z` recommended.
- Resolution fixed 800x450 vs CSS-scaled canvas? → fixed internal resolution, CSS-scaled to fit.
