Title: RemoveEdgeProfile reads shaped coves correctly
- RemoveEdgeProfile no longer mistakes a curved cove cut through a leg (Admiral, Donna) for a 1" fillet, so it can't flatten the leg's shape.
- The chamfer running along such a curve is now recognised instead of being dropped.
- Large fillets on every edge of a block (with round corner patches) are still recognised and removed exactly.
