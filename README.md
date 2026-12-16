# Interactive Cube

A 3D cube you can spin, where every face is a small working app.

**Live demo:** https://mahanthdu2007-hue.github.io/Interactive-Cube/

| Face | App | What you can do |
|---|---|---|
| 01 | **Notes** | Type on lined paper. Saves automatically in your browser. |
| 02 | **To-do** | Add, tick off, filter and delete tasks. Saved in your browser. |
| 03 | **Snake** | Classic Snake with arrows, WASD or swipe. Keeps your best score. |
| 04 | **Draw** | Five colours, three brush sizes, undo, clear, and save as PNG. |
| 05 | **Focus** | Live analog and digital clock, plus a 5 / 15 / 25 minute focus timer with a bell. |
| 06 | **Mines** | 8×8 Minesweeper with 10 mines. Right-click, long-press or Flag mode to flag. |

## Controls

- **Drag** the background or any face's top bar to spin the cube. Let go and it settles on the nearest face.
- **Arrow keys** turn the cube a quarter turn. **1–6** jump straight to a face.
- **Scroll** over the background to step between faces.
- The dock at the bottom jumps to any face. **Roll** picks a random one.
- Add `#face=3` to the URL to open on a given face.

## How it works

- One `index.html` file. Plain HTML, CSS and JavaScript, with no frameworks and no build step.
- The cube uses CSS 3D transforms (`preserve-3d`, `matrix3d`). Its orientation is a 3×3 rotation matrix, so dragging always turns it the way your pointer moves, even from the top or bottom face.
- Only the face pointing at you takes clicks and keyboard focus. The other faces are `inert`.
- Sounds are made with the Web Audio API, so there are no audio files. The speaker button mutes them.
- Notes, tasks, the Snake best score and the last face you viewed are kept in `localStorage`.

## Run it locally

```bash
git clone https://github.com/mahanthdu2007-hue/Interactive-Cube.git
cd Interactive-Cube
# open index.html in a browser, or serve it:
python3 -m http.server 8000
```

Works in current Chrome, Edge, Firefox and Safari, on desktop and mobile.
