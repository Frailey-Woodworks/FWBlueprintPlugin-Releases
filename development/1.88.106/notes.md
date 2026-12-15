Title: Leg CNC profiles are drawn with the fewest lines and true arcs
- Each leg profile on the CNC nest sheet (Admiral and Custom legs, and the custom-width Crosby stretcher profile) is now one closed curve made of straight lines and true arcs, instead of a polyline of hundreds of tiny segments. The Admiral cove is a single arc. The shape stays within 0.002 in of the old outline.
- If a profile ever can't be fitted cleanly, it falls back to the old polyline, so the sheet always draws.
- Nest layout, boards, captions, quantities and dimensions are unchanged.
