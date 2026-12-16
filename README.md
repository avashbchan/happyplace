# Happy Place

*A TV you are not supposed to stop watching.*

LMC 2700 Final Project, made by Avneesh and Avash.

## ▶ Play

**In your browser:** `https://<your-github-username>.github.io/Happy-Place/`
(replace this line with your real link once GitHub Pages is on — see below)

**Offline:** download this repo (green **Code** button → **Download ZIP**), unzip it, and double-click `index.html`. No installs or internet needed. Works in Chrome, Edge, Firefox and Safari.

Turn your sound on.

## Controls

| Key | Action |
| --- | --- |
| `SPACE` | start / restart |
| `A` / `D` | previous / next channel |
| `←` / `→` or click left / right half of the screen | also change channel |

## What to expect

You flip through the channels of an old TV, looking for something worth watching. There is no way to win. A hidden timer starts when you press Space, and flipping doesn't change it. When it runs out, the glitches leave the TV and swallow the room. Every run ends in Game Over, by design.

## Course themes

Every channel and visual ties back to **AI over-reliance** or **AI secrecy**:

- **Over-reliance:** every channel says the TV is your happy place and all you need, like trusting AI over yourself.
- **AI secrecy:** the pink glitches are missing-texture placeholders, gaps standing in for what AI companies hide.
- **Endless AI feeds:** flipping channels mirrors scrolling AI content. Keep watching and the glitches consume you.

Readings: "This is nuts! More AI responsibility discussion" and Kosmyna et al. (2025), *Your Brain on ChatGPT*.

## For testing

- `index.html?fast` — hidden timer is 12–18 seconds instead of 45–90
- `index.html?debug` — shows the current state and the hidden timer
- `` ` `` (backtick key) — toggles the debug readout

All sounds are generated in code (Web Audio). Glitch texture and Game Over art are from our Milestone 2 sketches. The whole game is one self-contained `index.html`.

## Putting it online with GitHub Pages

1. Create a new **public** repository on GitHub named `Happy-Place`.
2. Upload the files from this folder (**Add file → Upload files**, drag them all in, **Commit changes**). Make sure `index.html` sits at the top level of the repo, not inside another folder.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, choose **main** and **/ (root)**, then **Save**.
4. Wait a minute or two, refresh the Pages settings, and your link appears at the top: `https://<your-github-username>.github.io/Happy-Place/`.
