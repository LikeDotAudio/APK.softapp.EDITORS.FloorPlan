# Contracts kept by EDITORS.FloorPlan

Line numbers are from the tree at the time of writing.

## The CAD block bridge: `cad.like.audio/host@1`

The schema is in EDITORS.CAD.Like.audio `contract/host@1/`. The client is the vendored `vendor/apk-softapp/apk-softapp.js`. It posts to `location.origin` only, and takes messages from `window.parent` only.

| Item | Value | Kept at |
|---|---|---|
| Block type | `floorplan` | `js/app.js:48` |
| Host link | `connectHost` | `js/softappLink.js:22` |
| Block fields | block type `floorplan`; `FloorPlanModel.toJSON()` | `js/floorPlanModel.js` |
| Editor sends | `editorReady`, `blockChanged`, `blockSave`, `editorClose` | `vendor/apk-softapp/apk-softapp.js:277` |
| Editor receives | `load`, `request` | `vendor/apk-softapp/apk-softapp.js:257` |

## App declaration (`describe`)

Declared with `APKSoftapp.describe()` at `js/app.js:21`. The `?` button (F1) shows these lists in the page.

### Inputs

| Name | From | Line |
|---|---|---|
| Floor plan block | the CAD (when opened from a drawing), or a .json file via Open Block | 25 |
| <plan>.ifc | Open Model: an IFC4X3 file (storeys → floors, spaces → rooms, occurrences → drops), or the plan .json | 26 |
| Part types | GET /api/bim/parts/<maker>/<model>.ifc: each placed part's own IFC type, embedded in Save Model | 27 |
| Discovered | the bus: what scanners and agents found (kinds in config/discovered.json), shown read-only | 28 |

### Outputs

| Name | To | Line |
|---|---|---|
| Floor plan block | the CAD on Save & Return and on every edit; standalone Save downloads <plan name>.json | 31 |
| <plan name>.ifc + .json | Save Model: the plan as IFC4X3_ADD2 (storeys, spaces, drops as occurrences, circuits; mm) and its native .json twin | 32 |
| <plan name>.geojson | a download (Export GeoJSON); a GIS convenience export only, it does not open back in | 33 |

### Controls

| Name | How | Line |
|---|---|---|
| Drop categories | pick the kind of drop to place | 36 |
| Place Drop Tool | toggle on, then click the plan to drop one at the snapped point | 37 |
| 📚 Library | pick a device from the BIM library (Ctrl+Shift+L), then click the plan to place it — or drag a part from the library onto the plan; it keeps its bimId and bimRef | 38 |
| Click a drop or room | select it; click empty plan to deselect | 39 |
| Inspector | drop refdes, label, category, circuit, room, X / Y (mm), Delete; room name | 40 |
| Discovered / Open Block / Open Model / Save Model / Export GeoJSON / Save & Return / Close | header buttons | 41 |

Problem codes from `contracts/problems/problems.json`: `bad_json`, `bad_input`, `file_unreadable`, `not_in_cad`, `bus_missing`, `save_failed`.

## Files

- `<plan name>.json`: the block, in metres.
- `<plan name>.ifc`: IFC4X3_ADD2, storeys, spaces, drops and circuits, in millimetres.
- `<plan name>.geojson`: export only.

The IFC code is `js/ifc/floorPlanIfc.js`. It follows ISO 16739-1:2024 (IFC4X3_ADD2) as ISO 10303-21 text.

## HTTP routes used (BIM server)

| Route | Kept at |
|---|---|
| `GET /api/bim/parts/<maker>/<model>.ifc` | `js/partTypes.js:13` |

## BIM library picker: `apk.bim.library@1`

`window.APKLibrary.pick({filter, multiple})` returns `[{bim, ref}]`. A cancel rejects with `AbortError`. A placed element keeps `bimId` and `bimRef` `{part, url, rev}`. Kept at `js/bimLibrary.js:21` (script address), `js/bimLibrary.js:26` (drag type `application/x-apk-bim`) and `js/bimLibrary.js:27` (Ctrl+Shift+L).

## Bus

`APKSoftapp.discovered()` with `config/discovered.json`; the list is read only.

## Configuration files

| File | Keys |
|---|---|
| `config/discovered.json` | `kinds` |

## Shared web files (vendored)

| File | What it gives |
|---|---|
| `vendor/apk-contracts/` | `window.APKContracts`: topic builders, presence rule, problem catalogue, design tokens |
| `vendor/apk-softapp/apk-softapp.js` | `window.APKSoftapp`: host bridge, `describe`, problem cards, `saveModel`, `openModel`, `discovered` |
| `vendor/apk-table/` | `window.APKTable`: every table on the page |
| `/FrontEnd/shared/apk-bus.js` | `window.APKBus`, from the portal, not vendored |

The copies are generated. Do not edit them here. The source is `shared/` in the APK.audio monorepo.

## Exported functions and classes

| Name | Kind | Kept at | What the source says |
|---|---|---|---|
| `PICKER_URLS` | const | `js/bimLibrary.js:21` |  |
| `setPickerUrls(urls)` | function | `js/bimLibrary.js:25` | Where this page loads the picker from, in order (a host's config point). |
| `BIM_MIME` | const | `js/bimLibrary.js:26` |  |
| `SHORTCUT` | const | `js/bimLibrary.js:27` |  |
| `loadLibrary({ doc = globalThis.document, urls = pickerUrls } = {})` | function | `js/bimLibrary.js:44` | window.APKLibrary, loading the picker the first time. |
| `bimRefOf(item)` | function | `js/bimLibrary.js:54` | The BIM reference as an element keeps it: {part, url, rev}, plus globalId once ROAD-3579 fills it. |
| `bimFields(item)` | function | `js/bimLibrary.js:63` | {bimId, bimRef} for an element made from a pick or a drop. |
| `pickFromLibrary(opts = {})` | function | `js/bimLibrary.js:69` | Open the library; |
| `isLibraryShortcut(e)` | function | `js/bimLibrary.js:80` | Is this the library shortcut (Ctrl/⌘+Shift+L)? |
| `libraryButton` | function | `js/bimLibrary.js:88` | The 📚 Library button: a click — or Ctrl/⌘+Shift+L anywhere on the page — opens the library and hands each picked {bim, ref} to onItems(items). |
| `readLibraryDrop(e)` | function | `js/bimLibrary.js:121` | {bim, ref} carried by a drop of the picker's drag source, or null. |
| `acceptLibraryDrops(el, onItem)` | function | `js/bimLibrary.js:131` | Let `el` take parts dragged from the library: onItem({bim, ref}, event). |
| `DROP_CATEGORIES` | const | `js/floorPlanModel.js:4` |  |
| `categoryForPart(bim = {})` | function | `js/floorPlanModel.js:17` | The drop kind a BIM part is drawn as (📚 Library, ROAD-3572): by its category and class. |
| `metresToMm(m)` | function | `js/floorPlanModel.js:33` | Lengths on screen are millimetres (every CAD dimension is in mm); |
| `mmToMetres(mm)` | function | `js/floorPlanModel.js:38` | A typed mm value back to the block's metres; |
| `calculatePolygonPerimeter(points)` | function | `js/floorPlanModel.js:46` | Computes polygon perimeter in meters |
| `UNCLASSIFIED` | const | `js/floorPlanModel.js:66` | Computes acoustic space metrics for a room using Sabine formula and wave-cutoff Schroeder frequency. |
| `ROOM_TYPE_PRESETS` | const | `js/floorPlanModel.js:73` | Design defaults per room type: mean absorption coefficient (ᾱ), target RT60 (s) and NC rating. |
| `calculateRoomAcoustics(room)` | function | `js/floorPlanModel.js:82` |  |
| `calculatePolygonArea(points)` | function | `js/floorPlanModel.js:122` | Computes polygon area in square meters using Shoelace formula |
| `isPointInPolygon(pt, polygon)` | function | `js/floorPlanModel.js:138` | Tests if point (x, y) is inside polygon |
| `DEFAULT_FLOORS` | const | `js/floorPlanModel.js:151` |  |
| `FloorPlanModel` | class | `js/floorPlanModel.js:266` |  |
| `renderFloorPlanSvg(model, options = {})` | function | `js/floorPlanSvg.js:11` |  |
| `FLOORPLAN_IFC_SCHEMA` | const | `js/ifc/floorPlanIfc.js:44` |  |
| `DEFAULT_STOREY_MM` | const | `js/ifc/floorPlanIfc.js:45` |  |
| `DROP_IFC` | const | `js/ifc/floorPlanIfc.js:49` | Drop category → [entity, PredefinedType, ObjectType?]. |
| `dropEntity` | const | `js/ifc/floorPlanIfc.js:60` |  |
| `toIfc(planIn, opts = {})` | function | `js/ifc/floorPlanIfc.js:95` | The plan (a FloorPlanModel, or its toJSON block) as one IFC4X3_ADD2 file. |
| `FloorPlanIfcError` | class | `js/ifc/floorPlanIfc.js:258` |  |
| `fromIfc(textIn)` | function | `js/ifc/floorPlanIfc.js:293` | An .ifc this editor wrote back into the plan block (what toJSON gives). |
| `partTypeEntity(file, partId)` | function | `js/ifc/partType.js:17` | The type entity of a part's file: the one tagged with the part id, else the only one. |
| `occurrenceOf` | const | `js/ifc/partType.js:27` | The occurrence entity a type entity types (ISO 16739: IfcXType → IfcX). |
| `embedPartType(w, F, textIn, pid)` | function | `js/ifc/partType.js:36` | Copy part `pid`'s type out of its .ifc text into StepWriter `w` (frame F of projectFrame). |
| `StepWriter` | class | `js/ifc/stepWriter.js:11` |  |
| `R` | const | `js/ifc/stepWriter.js:41` | A REAL; |
| `E` | const | `js/ifc/stepWriter.js:42` |  |
| `DERIVED` | const | `js/ifc/stepWriter.js:43` |  |
| `label` | const | `js/ifc/stepWriter.js:44` |  |
| `text` | const | `js/ifc/stepWriter.js:45` |  |
| `ident` | const | `js/ifc/stepWriter.js:46` |  |
| `int` | const | `js/ifc/stepWriter.js:47` |  |
| `bool` | const | `js/ifc/stepWriter.js:48` |  |
| `measure` | const | `js/ifc/stepWriter.js:49` |  |
| `projectFrame(w, app)` | function | `js/ifc/stepWriter.js:56` | The project frame every editor's file opens with: owner, units (mm, m², m³, s), the 3D Model context (Body, FootPrint) and the 2D Plan context (Annotation). |
| `stepHeader(name, stamp, app)` | function | `js/ifc/stepWriter.js:79` | The ISO 10303-21 header every editor's file carries. |
| `psetWriter(w, oh, ifcGuid)` | function | `js/ifc/stepWriter.js:88` | Property sets collected while writing, related at the end (one IfcRelDefinesByProperties each). |
| `bimApi` | const | `js/partTypes.js:10` |  |
| `partIfcUrl(pid, base = bimApi())` | function | `js/partTypes.js:13` | The URL of a part's .ifc type (ids are <maker>/<model>). |
| `partIdsOf(plan)` | function | `js/partTypes.js:19` | Every part id the plan's drops name, on every floor. |
| `loadPartTypes(plan, cache, { fetchFn = globalThis.fetch, base = bimApi() } = {})` | function | `js/partTypes.js:27` | Fetch the part types the plan needs (cache: Map pid → text / null). |
| `linkBlock(S, { editor, blockType, Model, getModel, setModel, filename, notice })` | function | `js/softappLink.js:20` | Link a model to the CAD. |
| `discoveredRow(t)` | function | `js/softappLink.js:43` | A discovered thing as a table row: identity is MAC, else serial, else agent — never an IP. |
| `discoveredRows(things)` | function | `js/softappLink.js:58` |  |
| `DISCOVERED_COLUMNS` | const | `js/softappLink.js:62` |  |
| `loadDiscoveredConfig(url = './config/discovered.json')` | function | `js/softappLink.js:74` | The kinds to show: a tunable in config/discovered.json, never a list in source. |
| `mountDiscovered(S, T, { button, panel, status, tableHost, tableId })` | function | `js/softappLink.js:90` | The Discovered button: toggles #discovered-panel, an APKTable of what the bus knows, with each thing's live state and why. |
| `openJsonFile(S, { what, onJson, accept = '.json' })` | function | `js/softappLink.js:133` | Open a block .json from disk into `onJson(parsed, file)`. |

## Launcher entry and tests

`display.json` names the launcher entry. `npm test` runs `node --test` (`package.json`).

## Audit additions

| Item | Content | Kept at |
|---|---|---|
| Block | `{type: 'floorplan', id, name, scaleRatio, pixelsPerMeter, width_m, height_m, activeFloorId, floors[], rooms, drops}`; `rooms` and `drops` mirror the active floor | `js/floorPlanModel.js:457` |
| Input form without floors | `rooms` and `drops` at the top go into the first default floor | `js/floorPlanModel.js:279` |
| Floor / room | floor `{id, name, level, elevation_mm?, rooms, drops}`; room `{id, name, color, ceilingHeight_m, roomType, meanAbsorption, target_rt60, nc_rating, mixPosition {x, y}, polygon[{x, y}], speakers?}` (metres) | `js/ifc/floorPlanIfc.js:73` |
| Drop | `{id, refdes, label, category, x, y, room, circuit, bimId?, bimRef?}`; `x`, `y` in metres | `js/floorPlanModel.js:348` |
| Drop categories | `AUDIO, VIDEO, DATA, SPEAKER, MIC, POWER, ACOUSTIC_PANEL, DIFFUSER, ACOUSTIC_MIC` | `js/floorPlanModel.js:4` |
| Room types | `Control Room (LEDE)`, `Iso Booth`, `Live Studio`, `Equipment / Machine Room`, `Production Space`, `Unclassified` | `js/floorPlanModel.js:73` |
| GeoJSON export | `FeatureCollection`; room `Polygon` `{id, name, kind: 'room', area_sqm, acoustics}`; drop `Point` `{id, refdes, label, category, room, circuit}`; coordinates in plan metres, not longitude and latitude; MIME `application/geo+json` | `js/floorPlanModel.js:418` |
| Open Block | accepts `.json`, `.geojson`; refuses a bare GeoJSON export | `js/app.js:354` |
| File names | plan name in lower case, spaces to `_` | `js/app.js:57`, `js/app.js:380` |
| Table id | `floorplan-discovered` | `js/app.js:371` |
| SVG hooks | `#floorplan-canvas-svg`, `.drop-marker[data-drop-id]`, `.room-group[data-room-id]`, `.floor-tab[data-floor-id]` | `js/floorPlanSvg.js` |
| API base override | `window.APK_BIM_API` (default `/api/bim`); `Accept: model/step, application/x-step` | `js/partTypes.js:10` |
| Schema id | `apk.floorplan/ifc@1`; storey height when not stated 4000 mm per level | `js/ifc/floorPlanIfc.js:44` |
| Drop to IFC | SPEAKER, MIC, VIDEO: `IfcAudioVisualAppliance`; AUDIO, DATA, POWER: `IfcOutlet`; ACOUSTIC_MIC: `IfcSensor`; ACOUSTIC_PANEL, DIFFUSER: `IfcCovering`; other: `IfcBuildingElementProxy` | `js/ifc/floorPlanIfc.js:49` |
| IFC sets | `APK_FloorPlan {Schema, PlanId, ScaleRatio, PixelsPerMetre, Width, Height, ActiveFloorId, Extra}`; `APK_FloorPlanStorey`; `APK_FloorPlanRoom`; `APK_RoomAcoustics`; `APK_FloorPlanDrop`; `APK_Part` (stub type); `Pset_SpaceCommon`; `Qto_SpaceBaseQuantities`. `Extra` holds other keys as JSON | `js/ifc/floorPlanIfc.js:107` |
| Other IFC content | mix position: `IfcAnnotation` `LISTENING_POSITION`; named circuit: `IfcDistributionCircuit` + `IfcRelAssignsToGroup` | `js/ifc/floorPlanIfc.js:188` |
| Read errors | `FloorPlanIfcError`, code `bad_input` | `js/ifc/floorPlanIfc.js:258` |

## Audit coverage

Read in full: `js/app.js`, `js/floorPlanModel.js`, `js/partTypes.js`, `js/ifc/partType.js`, `js/ifc/floorPlanIfc.js` and `js/floorPlanSvg.js` (long lines cut), `config/discovered.json`, `display.json`. `js/softappLink.js`, `js/bimLibrary.js`, `js/ifc/stepWriter.js` have the same bytes as files read in EDITORS.DSPmockUp, EDITORS.BOM and EDITORS.DrawingSheet.
Read in part: `index.html` (buttons and script tags).
Not read: `css/`, `package.json`, `README.md`, `scripts/`, `test/`, `vendor/`.
