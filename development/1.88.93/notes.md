Title: Moving a block to another layer brings its contents along
- Changing a block's layer by any route (Layers panel right-click "Change Object Layer", ChangeLayer, the Properties panel) now runs FWBlockLayer on it automatically, so the block shows the new layer's colour, visibility and lock.
- Plain objects and blocks that were not moved are not touched. Linked blocks are skipped with a note, as with FWBlockLayer.
- It is its own Undo step: one Undo puts the contents back and leaves the block on its new layer.
- FWBlockLayerAuto turns this on or off (on by default).
