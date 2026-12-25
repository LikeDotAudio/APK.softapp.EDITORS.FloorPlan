# Architecture of EDITORS.FloorPlan

Plain ES modules and one HTML page. No build step. No server of its own.

## Flow

```text
index.html
  vendor scripts: APKContracts, APKBus (from the portal), APKSoftapp, APKTable
  js/app.js  (the page)
    -> js/floorPlanModel.js  (model)
    -> js/softappLink.js  (CAD link)
    -> js/ifc/floorPlanIfc.js  (IFC twin)
  parent window (CAD)  <-- cad.like.audio/host@1: floorplan -->  this page
```

## Modules

| File | Lines | First line of its own description |
|---|---:|---|
| `js/app.js` | 403 | No header comment |
| `js/bimLibrary.js` | 138 | 📚 THE BIM LIBRARY, CALLED UP HERE (ROAD-3572). The owner, 2026-11-06: "anytime there |
| `js/floorPlanModel.js` | 472 | No header comment |
| `js/floorPlanSvg.js` | 245 | Text and attribute values into SVG markup: "Live & Control" must not end the document. |
| `js/ifc/floorPlanIfc.js` | 394 | THE FLOOR PLAN AS IFC4X3_ADD2 (IFC-CORE-DELTAS cad-8) |
| `js/ifc/partType.js` | 117 | A BIM PART'S OWN IFC TYPE, EMBEDDED (ROAD-3582 r4) — the same way EDITORS.PowerChain does it. |
| `js/ifc/stepWriter.js` | 104 | A STEP file written one entity at a time, numbered in the order added — so |
| `js/partTypes.js` | 43 | THE DROPS' PART TYPES (ROAD-3582 r4) — a drop placed from the BIM library is an occurrence of |
| `js/softappLink.js` | 162 | softappLink.js — this editor on the one softapp client (ROAD-3490). |

## State and tests

The page holds the model in memory. It writes nothing to `localStorage`. Tests run under Node with `npm test`; they drive the model, the IFC writer and the host link without a browser.
