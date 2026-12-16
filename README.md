# Stick Arena

A neon stickman arcade shooter made for projecting on a wall. The background is pure black, so only the fighters, tracers and blood light up. The whole game is one HTML file that runs in any modern browser.

**Play:** https://lordaudiez.github.io/stick-arena/

## Modes

- PvP: free-for-all or two teams
- PvE: zombie waves co-op, or zombies plus free-for-all or teams
- Shooting range with a developer panel
- Map editor with saved templates

## Gun-fu

- Shoot when you are right next to an enemy to take them down instead. The move depends on the situation: a grab and point-blank shot, an execution from behind, a knee strike, a shoulder throw, a leg sweep, a push kick or a stomp on zombies, a pistol whip when the gun is empty, or a dash cut with a blade.
- Control comes back the moment the hit lands. Shoot next to the next enemy to lunge straight into another takedown and build a combo.
- A roll or a jump before the hit lands cancels the move, so you are never locked in.
- You can shoot while rolling, sliding and flipping, and the gun stays on target.
- Kills while rolling, flipping, sliding or in the air, and kill streaks, get a style call.
- Settings › Action: **Gun-fu takedowns**, **Slow motion on kills** and **Cinematic camera** can each be switched off. Settings › Match › **Damage** set to *Deadly* means one head hit, two body hits or three limb hits kill.

## Bullet impacts

Bullet hits use ImpactFX. Each hit throws dust, grit, sparks and a short flash off the surface it hits, and no two hits look the same. Hits on a body throw blood mist along the bullet's path.

- **Surface:** each map has one. Arena Classic, Turbine Towers and Blank Wall are concrete. Slide Valley and the shooting range are dirt. Ice slopes throw snow powder, and bounce pads throw sparks. In the map editor, **Surface** sets your own map to concrete, dirt, sand, wood, grass or metal.
- **Weapon:** pistols give a small puff, rifles and machine guns a bigger jet, shotguns a spray of small hits. The Barrett, the M2 and the Gatling give a small blast with chunks.
- **Settings:** Screen › Effects quality sets how big and how many (Ultra is the full effect, Low is light enough for phones). Blood › Blood turns the blood mist off, or makes it heavier on Extreme.

## Settings

Open **Settings** from the main menu, or press ⚙ at the top right during a match. Settings are split into sections so each screen stays short:

| Section | What it covers |
|---|---|
| Match | score to win, weapon crates, damage, bot skill, friendly fire |
| Action | gun-fu takedowns, slow motion on kills, cinematic camera |
| Blood | amount of blood, blood left on walls, clearing the wall |
| Screen | camera, effects quality (also how big bullet hits are), front or rear projection, map lines |
| Sound | volume, human screams |
| Touch | layout editor, aim assist, hold to fire, hiding the sticks, opacity, aim line, vibration |
| Help | controls for every device and the tracer colours (main menu only) |

On/off settings are switches, and settings with a few choices are rows of buttons. Each setting has a one-line explanation under its name. The game remembers the last section you opened.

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

Friends on a computer move with WASD or the arrow keys, aim with the mouse, or use a gamepad. The host's match keeps running when its browser tab is in the background, and in an online room the host's match rules are used.

The host's browser runs the match. Guests send their controls, and the host sends the match state back about 15 times a second. Online play uses Firebase Realtime Database on the free Spark plan, with anonymous sign-in.

### One-time setup

`firebase-config.js` needs the web API key of the Firebase project `stick-arena-88a7c`. Copy it from the Firebase console: **Project settings › General › Your apps › stick-arena-web › Config**, then paste it in place of `PASTE_YOUR_WEB_API_KEY_HERE`. The database rules in `database.rules.json` control what guests can write.

## Files

- `index.html`: the whole game, with its sounds embedded
- `firebase-config.js`: Firebase settings for online play
- `database.rules.json`: the Realtime Database rules used by the project
