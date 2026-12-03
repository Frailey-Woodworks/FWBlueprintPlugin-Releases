Sheet export

- ConsoleSheetExport now includes parts you copied from a build-package page and placed on a cut sheet. Before, anything still carrying build-package markers was left out of the cut-sheet image even when it sat on that sheet's Cut List layer inside the frame (Donna Haynes sheet 8: the exploded frame assembly was missing). Build-package drawings that are not on the Cut List layer still stay out of cut sheets. Nothing is moved and no markers are removed.
- Switch: "Export build-page copies placed on a cut sheet" on the Dev tab; OFF restores the earlier behaviour.

Tested on the Home PC with a copy of Donna Haynes (sheet 8 parts on the Cut List layer): 1.88.83 exported 14 of sheet 8's 20 parts; 1.88.84 exports all 20, including the 6 assembly parts. The other 8 sheets are identical between the two versions.
