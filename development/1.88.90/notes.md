Blocks follow their layer (FWBlockLayer)

- New command FWBlockLayer (also on the Tools tab: "Blocks to layer"). Select blocks and pick a layer. The blocks move to it and now take that layer's colour, hide when the layer is off and lock when it is locked, like any other object.
- Colours and materials set directly on parts inside a block (brass screws, black hinges) are kept.
- This changes the block itself, so every copy of that block follows its own layer. The command line says how many copies that affects. One Undo reverts the whole command.
- Linked blocks are skipped with a message. Run it with ConvertLinked=Yes to embed them first.
- The parts inside blocks move to a new layer, "FW Block Contents". Keep that layer on.
- FWBlockLayerRestore puts the original inner layers back. FWBlockLayerAudit lists the blocks that won't follow their layer.
- -FWBlockLayer takes a layer name, for scripts.
