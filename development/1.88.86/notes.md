Build package export

- BuildPackageExport now includes parts you copied onto a page from another build run. Before, a part tagged with a different run than its page was treated as a leftover and left out (Donna Haynes page 7: the bookcase was missing; only the door stopper and note exported). A copied part exports when it is on that package's Build Package layer, inside the page frame, and not inside any other page frame. Real leftovers (still inside their own run's page, or on another version's layer) stay out. Nothing is moved and no markers are removed.
- Switch: "Export parts copied from another build run" on the Dev tab; OFF restores the earlier behaviour.

Tested on the Home PC with a copy of Donna Haynes: 1.88.84 exported 2 objects on page 7; 1.88.86 exports 25, including all 23 bookcase parts. The other 8 pages are identical between the two versions.
