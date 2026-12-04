Remove edge profiles (RemoveEdgeProfile)

- New command RemoveEdgeProfile (also on the Tools tab: "Remove edge profiles"). It takes chamfers, roundovers and the Toolkit fingernail back to sharp edges.
- It reads the part as it is now, so it still works after you lengthen, scale, dado or cut the part. Straight, curved and freeform edges all work.
- Pick whole parts, single edges or the profile faces. Filter by Type (chamfer, fillet, fingernail) and MinSize/MaxSize. MatchPicked takes every profile of the same type and size.
- An orange preview shows what will go, with a count. Enter removes; one Undo puts it all back.
- Anything it can't rebuild safely is skipped, with the reason on the command line. Inside-corner profiles on curved faces are skipped for now.
- Every changed part ends with MergeAllCoplanarFaces and ShrinkTrimmedSrf.
- One edge takes about 4 ms and a typical part under 60 ms. Whole models run in the background with progress, and Esc cancels with nothing changed.
