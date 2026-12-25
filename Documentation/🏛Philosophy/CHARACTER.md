# Character of EDITORS.FloorPlan

The quotes are lines from this repository.

## Voice

### Its example of a bad guess

> B storage" is not a live room. No type → Unclassified, said on the plan.
>
> `js/floorPlanModel.js:91`

### A small escape that matters

> Text and attribute values into SVG markup: "Live & Control" must not end the document.
>
> `js/floorPlanSvg.js:6`

### It cares where the label sits

> The name/type/acoustics block sits along the room's bottom edge, not at its centre, where drops and the mix position usually are.
>
> `js/floorPlanSvg.js:92`

### A negative zero is not written

> A REAL; -0 written as 0.
>
> `js/ifc/stepWriter.js:40`

## Odd choices and why

- The mix position is an `IfcAnnotation` named `LISTENING_POSITION`. IFC has no word for a sweet spot.
- Acoustic targets go in `APK_RoomAcoustics`, because IFC has no acoustic target for a space.

## Scars shared with the family

- The editor uses the one softapp client. It replaced a private block bridge in each editor (see the header of `vendor/apk-softapp/apk-softapp.js`).
- The client shows a problem as a card with a code, a cause, steps and Retry (`showProblem`).
