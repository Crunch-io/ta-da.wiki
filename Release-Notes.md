### 2.24.25 

- 
- In addition to SPSS .sav format, you can now export a dataset as CSV.
- SPSS export respects the order of the variables in the dataset instead of tossing them in at random.
- You can now choose in a table to show discrete values of numeric variables instead of ranges (bins).
- Likewise, you can change the rollup of datetime variables in a table.
- A plethora of cross-browser issues were addressed by contributor @markrian. We are grateful.
- The variables catalog now contains the information you need to make a typical (‘rolled up’) query for datetime variables.
- Streaming clients now receive emails when contents contain errors, so they can put away their :crystal_ball:
- Fixed: if the order of subvariables was changed, appending data afterward resulted in a ‘conflict’. Now, it appends (and in the correct order)
- Fixed: making and reverting savepoints caused a gateway timeout. No more!
- Fixed: the variable organizer wouldn’t let you create the same-named subfolder in two folders. Now it does.
- Fixed: excel export of an analysis containing tabs (3-way tables) assumed that all tabs had the same length and interrupted them to place the following tab. It has been taught not to interrupt.
- Fixed: a bug that prevented the datasets list from scrolling and loading more than the initial 40 datasets.
- Fixed: a bug that prevent the application from loading at all in Internet Explorer. 

### 2.24.0

- **labs** users can now create *tab books* by right-clicking “Export” in “multitable” view. A tab book is an excel workbook with one sheet per variable crossed by the columns defined in the given multitable.
- Fixed: left-clicking to export a single multitable sometimes didn’t do anything (failed silently). Now it exports.
