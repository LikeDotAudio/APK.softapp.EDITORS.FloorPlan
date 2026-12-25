# Floor Plan Editor: user manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This editor makes a facility floor plan with floors, rooms and numbered drops. A drop is a data, power, audio, video, speaker, microphone or acoustic point. Each room shows a reverberation estimate from the Sabine formula.

## Before you start

- A web browser.
- The repository served over HTTP. The page uses ES modules, so a `file://` address does not work.

## Start the editor

1. In the APK.audio OS, open **Design → Floor Plan Editor**.
2. On the portal, open `http://<host>:8080/Softapps/EDITORS/EDITORS.FloorPlan/`.
3. Alone, serve this folder over HTTP and open `index.html`.

The portal serves the copy that is in its image. Rebuild `WEB.Frontend-Assets` after you change this repository.

Without the portal, the page has no bus. File functions still work.

## Screen

![Floor Plan Editor](../%F0%9F%93%B8Shots/floor-plan.png)

*Standalone page with the built-in sample floors.*

- The header shows total area, rooms and drops.
- Each room box shows its type, area, RT60, Schroeder frequency and NC rating.
- Room types: Control Room, Iso Booth, Live Studio, Equipment / Machine Room, Production Space and Unclassified.
- The **?** button at the bottom left (or F1) lists inputs, outputs and controls.

## Operate

### Place drops

1. Select a drop type in **Drop Types**.
2. Press **Place Drop Tool**.
3. Click the plan. The drop snaps to a 500 mm grid.
4. Click a drop or a room to open the inspector.

### Place a library device

1. Press **📚 Library** and pick a part.
2. Click the plan to place it, or drag the part onto the plan.

### Edit

1. Change reference, label, category, circuit, room and position in the inspector.
2. Press **Delete** to remove a drop.
3. Change floors with the tabs above the plan.

### Save and open

1. Press **Save & Return** to send the block to the CAD.
2. Press **Save Model** to write `<plan name>.ifc` and `.json`.
3. Press **Export GeoJSON** for a map tool.
4. Press **Open Block** or **Open Model** to load a file.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| Open refuses a GeoJSON file | GeoJSON has no floors, rooms or drops | Open the block `.json` or the `.ifc` |
| A room shows Unclassified | It has no room type | Set `roomType`; the name is not used |
| A library drop has a stub type | The part type did not answer | Start the BIM library and save again |

## Limits

- Acoustic values are estimates from default absorption for each room type.
- Screen lengths are millimetres. The saved block keeps metres.
- GeoJSON is an export only.
