Title: Blueprint v2 layout (FWLayoutV2 dev command)
- New dev command FWLayoutV2: lays out the cut-list pages from the v2 tags on a new layer, <Piece>::Blueprint v2::Cut List, next to your v1 pages. It never changes the source parts, and one Undo removes a run.
- Pages follow your finished pages: Top and Bottom on page 1; back, shelves and walls next; then doors, handles, record well and legs with CNC last. Parts in a group are butted together, with red stock text and v1's dimensions (overall dimensions plus notch and cutout positions).
- Frame doors, drawers, record wells, handles, turntables, wine racks and legs reuse the existing v1 recipe pages unchanged.
- Identical boards: up to 2 are each drawn; 3 or more show one drawing with "Qty: N". Shelves of different sizes each get their own drawing, set apart. "Qty" is printed only for 2 or more.
- Record dividers (steel) are left off. A single door lies with its height across the page. A joined door front stays one strip.
- Parts it can't classify are still drawn, in a flagged "Other Parts" group, never dropped.
- Rerun keeps your notes and archives the previous run. FWLayoutV2 Check marks pages whose source parts have changed since the layout.
- Use: run FWTagV2 first, then select the parts (or Scope=WholePiece) and run FWLayoutV2.
