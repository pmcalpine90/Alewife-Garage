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

## Inspection entry

Switch to **Entry** at the top of the side panel, or select a member in the 3D model and click **Add inspection**.

1. Pick the member from the **Level → Member type → Member** pull-down lists (each shows grid location and current rating), or type its ID. After you save, the form moves to the next member in the list.
2. Pick a rating: 4 Good, 3 Fair, 2 Poor, 1 Critical (or press 1–4).
3. Write a short condition statement (up to 160 characters), or tap a suggested phrase.
4. Check the date and inspector, then **Save entry** (or Ctrl+Enter). The form stays open for the next member.

Saved entries update the model, table and Excel report straight away and replace that member's sample history.

Where entries are kept:

- **On the Claude page**: in the page's shared database, so everyone the page is shared with (as Contributor or Editor) can add and see entries.
- **When opened from this repo**: in that browser only. Click **Download entries as CSV** and commit the file to this repo as `inspections.csv`.
  When the page is served from a web address (for example GitHub Pages), it loads `inspections.csv` automatically for everyone.
  When `index.html` is opened as a downloaded file, use **Import CSV** to load it instead.

## Floor plan

Switch to **Plan** to see one level at a time from above, drawn to scale on the A–K / 1–12 grid.

- Pick the level (L1 Grade to L5 Roof). Each plan shows that level's deck (double tees, beams, ramp, slab) and the columns standing on it.
- Members are colored by latest rating or by member type, the same as the 3D model.
- Click a member to see its inspection history. Scroll or pinch to zoom, drag to pan, **Fit** to reset.

## Table view

Switch between **3D model**, **Plan**, **Table** and **Entry** at the top of the side panel. The table lists every member
with its latest rating, last inspection date and latest finding, and can be filtered by:

- **Condition**: 4 Good, 3 Fair, 2 Poor, 1 Critical
- **Level**: L1 to L5
- **Column line**: a lettered line (A–K) and/or a numbered line (1–12); a member matches when it sits on or spans that line
- **Member type** and **Member ID**

Click a column heading to sort. Click a row to open that member in the 3D model with its inspection history.
Tick **Show only these in the 3D model** to hide everything that doesn't match the filters.
**Export these rows to Excel** saves the filtered rows as an Excel report.

## Excel report

Click **Export Excel report** in the side panel to download a workbook (`.xlsx`) with four sheets:

- **Summary**: counts by rating for each level and each member type, with average rating
- **Watch list**: members whose latest rating is 2 (poor) or 1 (critical)
- **All members**: latest rating, finding and change since the first inspection for every member
- **Inspection history**: one row per inspection

Tick **Only levels and members shown** to limit the report to what is currently visible in the model.
The report reflects any imported CSV data and states which members still use sample data.

## Importing inspection data

CSV columns: `member_id,date,rating,description` (an optional `inspector` column is kept by the entry page)

- `date` as `YYYY-MM-DD`
- `rating` from 1 to 4
- Imported rows replace the sample history for each member listed.

Example member IDs: `DT-L3-4/5-CD-2`, `RDT-L3-2/3-CD-1`, `IT-L3-6-AB`, `COL-D4-L1/L2`, `SOG-1/2-AB`.

## Geometry source

Grid spacing and framing:

- Lines A–K: 45′, 36′, 36′, 18′, 36′, 36′, 36′, 36′, 45′
- Lines 1–12: 63′ ×4, 36′, 63′ ×5, then 17′ (to 11.5) and 18′-3″ (to 12)
- L2 deck stops at line B and line 11; light well open in bay 5–6 from B to J on every elevated level
- Vehicle ramp in bay 2–3 from B to J, rising one level west to east, with a break 18′ east of line E

11′ floor-to-floor height, member section sizes, and the ramp beam arrangement.
Perimeter spandrel beams are intentionally omitted.
