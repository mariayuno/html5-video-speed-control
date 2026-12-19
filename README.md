# HTML5 Video Speed Controls

A lightweight **userscript** that adds keyboard shortcuts, an on-screen speed button and frame stepping to HTML5 video. It works on almost any site, including sites that hide the player in an iframe or fight your speed changes (JW Player and similar).

**Current version:** 2.6

---

## Features

- **Keyboard speed control** in 0.1× steps from 0.1× up to 16×, plus a reset key and a cycle key
- **Frame stepping** one frame forward or back (pauses the video)
- **On-screen speed button** showing the current speed. It sits in the player's own control bar when it recognises one, and otherwise floats over the video corner
- **Control panel** with − / + buttons, a slider, 1× / 2× / 3× presets and a reset button
- **Toast message** showing the new speed or the frame action
- **Per-tab speed memory** so your speed survives pause, seek and episode changes within the tab
- **Works where plain scripts break**
  - Players inside cross-origin iframes
  - Videos hidden in shadow DOM
  - Players that reset `playbackRate` right after you set it
  - Single-page sites that add or replace `<video>` elements on the fly
  - Fullscreen, where the UI stays on top of the player

---

## Installation

1. Install a userscript manager:
   - [Tampermonkey](https://tampermonkey.net/) (Chrome, Edge, Firefox, Safari)
   - [Violentmonkey](https://violentmonkey.github.io/) (Firefox, Chromium)
2. Open the script and confirm the install prompt:

   [**Install videospeedcontrols.user.js**](https://raw.githubusercontent.com/mariayuno/html5-video-speed-control/main/videospeedcontrols.user.js)

The script declares an update URL, so your manager will offer new versions automatically. You can force a check from the manager's dashboard.

> **Embedded players need the script in frames.** Most managers inject into iframes by default. If the speed button never shows up on a site with an embedded player, check that your manager is allowed to run on all frames and on the player's domain, not only on the page you opened.

---

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| **D** | Speed up by 0.1× |
| **S** | Slow down by 0.1× |
| **R** | Reset to 1.0× |
| **G** or **\\** | Cycle through 1× → 2× → 3× |
| **Q** | Previous frame (pauses the video) |
| **E** | Next frame (pauses the video) |

Notes:

- Shortcuts are ignored while you type in a text field, and when Ctrl, Alt or Cmd is held.
- The script handles the key before the page does, so it overrides a site's own shortcut on the same key (for example `S` for search on some sites). Change the keys in `CONFIG.KEYS` if that bothers you.
- If the player is in an iframe and the page you are focused on has no video, the key is passed on to the larger iframes on the page. You do not have to click inside the player first.

---

## On-screen controls

**Speed button.** A small `1.0x` label.

- It appears in the player's control bar when the player is recognised (YouTube, Vimeo, Twitch, Video.js, Plyr, JW Player, and generic `control-bar` / `player-controls` class names).
- Otherwise it floats in the top-left corner of the video and follows the video as it moves or resizes.
- It is dimmed while the speed is 1.0× and fully visible at any other speed.

**Panel.** Click the button to open it.

| Control | Action |
|---------|--------|
| − / + | Step the speed by 0.1× |
| Slider | Drag between 0.1× and 4× |
| 1x / 2x / 3x | Jump to a preset |
| ↺ | Reset to 1.0× |

Click anywhere else to close it.

---

## How it handles stubborn players

- **Speed locking.** Some players (JW Player is the common one) overwrite `video.playbackRate` right after you set it. Once you pick a speed, the script ignores other writes to that video's rate, and it also sets the speed through JW Player's own API when that exists.
- **Shadow DOM.** Custom-element players hide their `<video>` in a shadow root. The script tracks shadow roots as they are created and searches them.
- **Iframes.** Key presses are relayed into player iframes (see Keyboard shortcuts).
- **Early start.** The script runs at document start, so it is in place before the player is created.
- **Self-repair.** If the site re-renders and removes the button, a watchdog puts it back.

---

## Configuration

Edit the `CONFIG` block at the top of `videospeedcontrols.user.js`.

| Option | Default | Meaning |
|--------|---------|---------|
| `SPEED_STEP` | `0.1` | Change per key press |
| `MIN_SPEED` / `MAX_SPEED` | `0.1` / `16` | Allowed range for keys and the panel buttons |
| `CYCLE_SPEEDS` | `[1, 2, 3]` | Speeds used by the cycle key and the preset buttons |
| `TOOLTIP_DURATION` | `1500` | How long the toast stays, in ms |
| `FLOAT_CORNER` | `top-left` | `top-left`, `top-right`, `bottom-left` or `bottom-right` |
| `FLOAT_OFFSET` | `12` | Pixels between the floating button and the video edge |
| `KEYS` | see above | Rebind any shortcut |
| `TOOLBAR_SELECTORS` | list | Control bars the button can attach to. Add your own `[selector, 'append' or 'prepend']` pairs |

Your manager may overwrite local edits when it updates the script. Disable auto-update for it, or keep your changes in a separate copy.

---

## Known limitations

- **The site's own speed menu may stop working.** After you pick a speed with this script, a player's own speed menu cannot change it. Use the keys or the on-screen controls instead.
- **Speed memory is per tab and per site origin.** It does not carry across tabs, and a player on a different domain than the page remembers its speed separately.
- **Frame stepping is approximate.** The frame rate is estimated from playback statistics and falls back to 30 fps.
- **Key relay only reaches iframes at least 300×150 px.** Tiny iframes such as ads are skipped on purpose.
- **Closed or sandboxed frames.** If your manager cannot inject into a frame, nothing in this script can reach the video inside it.
- **Canvas players.** Sites that draw video to a `<canvas>` instead of using a `<video>` element are not supported.

---

## Troubleshooting

**Nothing happens on a site.**

1. Check the manager shows the script as enabled and at the latest version.
2. Start the video, then press F12 and open the Console. Use the dropdown at the top (it says "top") to switch to the player's frame if the page has one.
3. Run:

   ```js
   console.log(JSON.stringify({
     frame: location.href,
     videos: document.querySelectorAll('video').length,
     button: !!document.querySelector('#vsc-float'),
     rate: document.querySelector('video')?.playbackRate,
     locked: !!document.querySelector('video')?.__vscLocked
   }, null, 2));
   ```

   - `videos: 0` means the video is in a different frame. Switch the console dropdown and run it again.
   - `videos: 1` but `button: false` means the script is not running in that frame. Check your manager's frame and site-access settings.
   - `button: true` but the keys do nothing: run `window.addEventListener('keydown', e => console.log(e.key), true)` and press a key. If nothing prints, the page is blocking key events.

**The toast says 2.0× but the button shows 1.0×.** The player reset the speed. Make sure you are on version 2.6 or later, which locks the rate.

**The speed button covers part of the player.** Change `FLOAT_CORNER` in `CONFIG`.

---

## Credits and license

Originally created by [lunagus](https://github.com/lunagus/html5-video-speed-control). This fork is maintained by [mariayuno](https://github.com/mariayuno/html5-video-speed-control).

Released under the MIT license, as declared in the script header.

Issues and pull requests are welcome on this repository.
