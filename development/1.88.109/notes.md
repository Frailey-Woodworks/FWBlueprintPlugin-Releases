Title: RemoveEdgeProfile removes chamfers that run around rounded corners
- Chamfers that follow a curved face, such as a small chamfer running along an edge, around a rounded plan corner and across the end, are now removed together and rebuilt sharp, with one face per surface. Before, they were skipped or left the part with extra faces.
