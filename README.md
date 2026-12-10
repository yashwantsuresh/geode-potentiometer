# Geode Potentiometer

A self-contained Canvas puzzle set in a crystalline geode. Open [index.html](index.html) in a browser to play. No installation or build step is required.

## Objective

Split a fixed voltage supply between Motor A and Motor B. Sliding a contact by one node costs one move. Each new exact match refunds two moves. A crystal strike knocks a contact away and costs two moves.

| Stage | Rails | Voltage per step | Starting moves |
| --- | --- | --- | --- |
| Calibration | 1 | 2 V | 4 |
| Resonance | 3 | 1 V, 2 V, 3 V | 10 |

In Resonance, an orange countdown indicates which node will strike. Keep that node clear through the strike. Clearing Calibration unlocks Resonance in the stage picker. Best remaining moves are saved in the current browser.

## Controls

| Action | Input |
| --- | --- |
| Slide | Left/Right, A/D, click or drag a rail, or use the on-screen buttons |
| Select a rail | Up/Down, W/S, or click the rail |
| Preview a node | Hover over it with a mouse |
| Undo one unmatched Calibration move | Z or Undo |
| Pause or resume | P, Esc, or the pause control |
| Restart | R or Restart level |

## Design references

- [Into the Breach](https://subsetgames.com/itb.html) for showing danger ahead of its effect.
- [LYNE](https://thomasbowker.itch.io/lyne) for legible paths and soft feedback sounds.
- [Filament](https://store.steampowered.com/app/1137350/Filament/) for the presentation of electrical connections.
- [Baba Is You](https://hempuli.itch.io/baba-is-you) for accessible undo and restart controls.
