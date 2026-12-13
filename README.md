# Stick Arena

A neon stickman arcade shooter made for projecting on a wall. The background is pure black, so only the fighters, tracers and blood light up. The whole game is one HTML file that runs in any modern browser.

**Play:** https://lordaudiez.github.io/stick-arena/

## Modes

- PvP: free-for-all or two teams
- PvE: zombie waves co-op, or zombies plus free-for-all or teams
- Shooting range with a developer panel
- Map editor with saved templates

## Controls

| Device | Move | Jump | Crouch / slide | Shoot | Reload | Swap | Roll |
|---|---|---|---|---|---|---|---|
| Keyboard 1 | A / D | W or Space | S or C | F or mouse | R | Q or X | double-tap A / D |
| Keyboard 2 | ← / → | ↑ | ↓ | / or Numpad 0 | ; or Numpad 3 | , or Numpad 2 | . or Numpad 1 |
| Phone / tablet | left stick | push up | pull down | right stick (tap or drag) | button | button | double flick |

Gamepads and arcade sticks also work. Esc pauses.

## Online play

Choose **Play online** from the main menu.

1. **Host a room** on the screen that runs the match, such as the projector PC. Pick a mode and a map. The lobby shows a room code and a QR code.
2. Friends open the game or scan the QR code, then type their name and the code. Each friend picks one of two ways to join:
   - **Play on this screen**: they watch the match on their own device.
   - **Use as controller**: their phone becomes a gamepad for the host's screen. On Android it vibrates on every shot.
3. The host presses **Start**. Friends can also join while a match is running.

The host's browser runs the match. Guests send their controls, and the host sends the match state back about 15 times a second. Online play uses Firebase Realtime Database on the free Spark plan, with anonymous sign-in.

### One-time setup

`firebase-config.js` needs the web API key of the Firebase project `stick-arena-88a7c`. Copy it from the Firebase console: **Project settings › General › Your apps › stick-arena-web › Config**, then paste it in place of `PASTE_YOUR_WEB_API_KEY_HERE`. The database rules in `database.rules.json` control what guests can write.

## Files

- `index.html`: the whole game, with its sounds embedded
- `firebase-config.js`: Firebase settings for online play
- `database.rules.json`: the Realtime Database rules used by the project
