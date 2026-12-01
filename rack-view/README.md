# Rack View

A rack for Bitwig Studio inspired by Reason's Rack view. Every track gets its own row with its full device chain, and device editors (EDV) open right under their track.

![Rack View as a full-height column between the Arranger and the Browser](images/rack-column.png)

- Full-height column between the Arranger and the Browser, or the whole window in **RACK** mode (next to ARRANGE / MIX / EDIT). Show/hide with the rack icon on the bottom bar.
- Rows can be collapsed; sends and mixer per row.
- Rack bar: whole window, width 40 % ↔ 75 %, scale 75–200 %.
- EDV in the rack: **Whole rack**, **Left side**, right-click menu.
- **Dual Display (Rack View)** profile.
- 9 shortcuts in Settings › Shortcuts › Rack View.

![EQ+ opened in the rack's EDV row under its track, with the track's sends shown](images/edv-in-row.png)

Not working yet: undocking the rack or an EDV to its own window.

Requires Patchbay 0.36.0-dev.17 or later (includes Framework: Panels, Settings, Actions and Menus). Bitwig 6.0–6.1.7; tested on macOS 6.1.7.

Author: MariusR
