# Alewife-Garage

3D model for inspection / assessment of the Alewife Station parking structure.

Interactive 3D model of the Alewife Station parking structure (grid A–K × 1–12, five levels).
Click any member (double tee, precast beam, steel HP column, vehicle ramp member or slab on grade)
to see its inspection history on a 1–4 condition scale (4 good, 3 fair, 2 poor, 1 critical).

**The inspection ratings and notes in the model are generated sample data, not real inspection records.**
Load real data with **Import CSV** in the page.

## Viewing

Download `index.html` and open it in a web browser (Chrome, Edge, Firefox or Safari).
It needs an internet connection to load the 3D library and fonts.

## Importing inspection data

CSV columns: `member_id,date,rating,description`

- `date` as `YYYY-MM-DD`
- `rating` from 1 to 4
- Imported rows replace the sample history for each member listed.

Example member IDs: `DT-L3-4/5-CD-2`, `RDT-L3-2/3-CD-1`, `IT-L3-6-AB`, `COL-D4-L1/L2`, `SOG-1/2-AB`.

## Geometry source

Grid spacing and framing extents follow the Walker Consultants condition-assessment plans R-101C to R-105B:

- Lines A–K: 45′, 36′, 36′, 18′, 36′, 36′, 36′, 36′, 45′
- Lines 1–12: 63′ ×4, 36′, 63′ ×5, then 17′ (to 11.5) and 18′-3″ (to 12)
- L2 deck stops at line B and line 11; light well open in bay 5–6 from B to J on every elevated level
- Vehicle ramp in bay 2–3 from B to J, rising one level west to east, with a break 18′ east of line E

Assumed, not from the drawings: 11′ floor-to-floor height, member section sizes, and the ramp beam arrangement.
Perimeter spandrel beams are intentionally omitted.
