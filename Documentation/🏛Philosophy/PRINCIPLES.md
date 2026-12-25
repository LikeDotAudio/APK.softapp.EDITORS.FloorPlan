# Principles of EDITORS.FloorPlan

Each principle points at the code that keeps it.

## Never guess a room from its name

The room type is its own field.

Kept at `js/floorPlanModel.js:90`.

## Millimetres on screen, metres in the block

Two functions convert at the edge only.

Kept at `js/floorPlanModel.js:29`.

## Round trip

`fromIfc(toIfc(plan))` is the plan again, and a test checks it.

Kept at `js/ifc/floorPlanIfc.js:36`.

## A drop from a part is that part

The part type is embedded with its own GlobalIds.

Kept at `js/ifc/partType.js:11`.

## An export that cannot open says why

A GeoJSON file gives a clear error.

Kept at `js/app.js:360`.
