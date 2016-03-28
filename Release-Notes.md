### 2.24.25 

- 
- In addition to SPSS .sav format, you can now export a dataset as CSV.
- A plethora of cross-browser issues were addressed by contributor @markrian. We are grateful.
- The variables catalog now contains the information you need to make a typical (‘rolled up’) query for datetime variables.
- Fixed: the variable organizer wouldn’t let you create the same-named subfolder in two folders. Now it does.
- Fixed: excel export of an analysis containing tabs (3-way tables) assumed that all tabs had the same length and interrupted them to place the following tab. It has been taught not to interrupt.
- 

### 2.24.0

- **labs** users can now create *tab books* by right-clicking “Export” in “multitable” view. A tab book is an excel workbook with one sheet per variable crossed by the columns defined in the given multitable.
- Fixed: left-clicking to export a single multitable sometimes didn’t do anything (failed silently). Now it exports.