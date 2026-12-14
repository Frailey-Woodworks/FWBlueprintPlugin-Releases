Title: RemoveEdgeProfile gives back each curved surface as one face
- After a profile is removed, a curved surface that the rebuild left in pieces is merged back into a single face. For example, the curved top profile a roundover used to follow now comes back as one face, where it used to be two tangent pieces with a seam. The shape and volume are unchanged.
- Seams the part already had are left alone. If a merge can't be made safely, the correct multi-piece solid is kept.
- Straight fillets, chamfers and fingernail crowns are removed exactly as before.
