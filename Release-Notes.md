### 2.26.28 (2016-05-24)

- Numeric variables, or categorical ones with numeric values, can now [display their mean](http://support.crunch.io/crunch/crunch_multitables.html#showing-means-in-a-multitable) when they are the row of a multitable.

- Several aspects of [decks](http://docs.crunch.io/#saving-analyses) were updated to behave as clients expect, learning some exciting new verbs like POST and PATCH.
- Users are now informed if they say something is gzipped and it isn’t. (Before, it was a server error.)
- _Projects_ can contain datasets that are only visible to editors (we call these “drafts”). The easiest way to toggle this is via R (`is.published(ds) <- TRUE`).
- A relatively arcane style issue was adjusted so that we believe text appears crisper and cleaner in the web app. As always, we’d love to hear any specific feedback. :art:
- [Importing](http://docs.crunch.io/#importing-data) and [appending](http://docs.crunch.io/#appending-data) data are now handled differently and more asynchronously in continued effort to fulfill requests in a timely manner.
- Speaking of importing and appending, sometimes we overzealously saved *lots* of versions. We’ve calmed that down to just the one.
- Items using a [`progress`](http://docs.crunch.io/#progress) would be “100%” even if they were 100% failed, which was misleading. It is important to acknowledge failure and learn from it, so now progress can help with that (it returns `–1` and status failed).
- Fixed: The API represented some items as if they were usable HTTP verbs that weren’t. We have helped it with its grammar.


### 2.26.18 (2016-05-21)

- Performance for making tab books, especially for very large datasets, is about 30% faster than before.
- Search results now consider the variable group from the variable order, so if you label something “demographics” and search “demographics” its variables will show up. Not sure why we didn’t think of that before!
- The application server is more independent of some of its underlying dependencies and can continue to function and retry if some services are temporarily unavailable.
- Icons for projects now always have a unique name so if you update it you won’t receive an outdated one from some cache in the cloud. After all, the cloud is just someone else’s computer. ⛅
- Array or multiple response derivations of combine-categories or shallow copy derivations in the past may not have aligned categories of subvariables correctly. How could we be so silly!
- SPSS dataset export was dropping string category names if they matched the numeric values (e.g., 1 labeled “1”). Although we think it a bit silly to do such a thing, users’ labels are now exported.
- Fixed: Closing a list of search results no longer annoyingly re-opens. Instead, it gets the hint to stop searching.
- Fixed: When the dataset catalog contained a large number of archived datasets, they could be counted as displayed even though they weren’t visible. Ghosts: busted! 🚫👻


### 2.26.9 (2016-05-19)

- The web app is now much faster at loading the variable catalog and order, because it no longer fills up the console while doing so. That was helpful, but faster if it just does its work and doesn’t talk about it so much.
- A new view in the “projects” feature of the app allows project admins to create projects.
- Fixed: the web app will load even if modules from a manifest can’t be loaded. Features depending on the modules won’t work, obviously, but now the problem is confined to actual dependencies.
- Fixed: Forked datasets issued a mysterious error about a frame directory when attempting to save a version. They haven’t been framed, and now versions are saved correctly.
- Fixed: an issue when working with datetime and categorical variables together could report an internal server error instead of a more helpful error telling a user how to correct their request.


### 2.26.1 (2016-05-16)

- Minor version bump because of a new way to manage (asynchronous, possibly parallel) ‘tasks’.
- When viewing a table with a numeric variable (or categorical with [numeric values](http://support.crunch.io/crunch/crunch_variable-properties.html#category-properties)), users can now right-click the variable to use its mean as the cell value in the table — since it’s already there, you said, ¿why not? — so we made that happen.
- In the ‘Projects’ _labs_ feature, organization of datasets into folders was improved (and [documented](http://docs.crunch.io/#datasets-order)); also, projects’ user membership 👤 and permissions [should be clearer](http://docs.crunch.io/#members).
- Users can better manage sharing and permission of datasets that pertain to Projects.
- Fixed: Results in exported tab books exclude rows filtered by dataset-level exclusions.
- Fixed: Downloading the same tab book again now actually downloads it instead of silently failing.
- Fixed: Remember 2.25.49, where one icon (👤) looked strange? Then one of their peers felt out of place, so we helped them feel welcomed and lined up too. 

### 2.25.79 (2016-05-12)

- 🔍 Some things were being indexed for search that led to results showing up when humans didn’t expect them.
- 🔎 Some different things were not being indexed for search that led to results not showing up when humans reasonably expected them.
- 🔍 Datasets accessible via team sharing weren’t playing well as a team; we coached them a bit.
- A brief spike (about a week) in some response times over 200ms has been corrected.

### 2.25.76 (2016-05-09)

- Large array or multiple-response variables could be slow retrieving their `subvariables` catalog, so we made that faster.
- Restoring a version sometimes timed out, which was a frustrating experience, like a cat knocking over an hourglass 🐈 ⏳. Stretching this analogy, we have moved the hourglass away from the edge of the table [(cat video)](https://www.youtube.com/watch?v=7XyijPE6P6E).
- Converting text variables to datetimes is more likely to work (if the values are formatted in the [one true and correct date format](https://xkcd.com/1179/)).
- Further work on deploying updates seamlessly, further diminishing the need to type the unpleasant word hiccough or even hiccup.
- Notifications in the web application relating to dataset state changes (such as someone else editing it) have been improved.
- Filters and some other analytic operations involving datetime variables were made faster. 📅 
- Fixed: saved analyses with means of numeric or scale variables were exporting percentages rather than means.

### 2.25.64 (2016-05-05)

- More validation (and better information about bad requests) is performed when [creating datasets by posting metadata](http://docs.crunch.io/#metadata-document-csv).
- (Potentially) long-running asynchronous tasks such as export and tab books are now handled better.
- Dataset sharing can now be revoked by email address (rather than just long cryptic user id).
- Deleting variables is now faster. 🚮 
- The datasets catalog could be excessively slow when it was large. Now it is faster.
- Fixed: CSV exporting.

### 2.25.52 (2016-05-03)

- Some old metadata items were collecting like dust bunnies 🐰. We have tidied them up.
- Long variable descriptions (often used for survey question wording) looked bad when editing variable properties. They now remain neatly in their box.
- Deployment was made faster, but may still produce momentary outages or hiccoughs. We are continuing to work on this so we never have to type ‘hiccough’ again.
- Moving between projects, datasets, and a particular dataset in the web application is smoother. Also, things like variable cards and the variables list in the side bar are refreshed when they should be.

### 2.25.49 (2016-05-02)

- 🔍 Search results beyond what fit on a page were not being shown.
- 🔍 When performing a search, result sets could be far too large.
- 🔍 Now, results themselves are paginated, so return faster; and you can navigate pages of them.
- 🔍 Search_queries_containing_underscores actually work now!
- Loading more variable metadata is much faster due to an optimization that recently became obvious.
- When deploying updates, continue to shrink necessity and duration of downtime as services restart.
- When creating datasets with a metadata document, we now accept the documented [Shoji:order](http://docs.crunch.io/#order).
- Also when creating datasets with metadata, we now handle `null` better and strive to provide better information about how we’re validating the input so users can produce correct payloads.
- Fixed: The 👤 icon in the web app likes to move around sometimes, so we have to find new ways to make it stay put.

### 2.25.48 (2016-04-28)

- Querying the dataset’s `state` could be slow sometimes, because it was doing some unnecessary things that it doesn’t do anymore.
- Relatedly, authorization checks in the server are dramatically faster now.
- The web app’s datasets list and search entry bar are lined up better now through judicious use of 📏 and 📐.
- Querying a `cube` of categorical arrays, especially with large datasets and large arrays, is considerably faster.
- Projects, a view that some users currently have but more will soon, received an update of its sidebar and fancy dynamic… ellipses when names don’t fit.
- Getting the variables catalog on large datasets took longer than it should. Now, because it is no longer an option to include subvariables in such a request, it is much faster. To get subvariable metadata, use the [`table`](http://docs.crunch.io/#table) endpoint with limit 0.
- Fixed: When importing a file, storage optimizations were being delayed longer than they should.

### 2.25.40 (2016-04-26)

- Derived variables in ‘My Variables’ can now be used to create multitables and filters.
- If an editor unweights or changes to an already-existing weight, other viewers no longer get a notification that the data has changed because it hasn’t.
- We now accept valid SPSS files with multiple `mrsets` defined that contain the same base variables (because we believe this is ill advised, the base variables are copied for subsequent multiple response or array definitions).
- In the [variable organizer](http://support.crunch.io/crunch/crunch_organizing-variables.html), now when you add a folder (➕📁), you can actually see the 📂New Folder you just added.
- When [dragging variables on tables and graphs](http://support.crunch.io/crunch/crunch_analyzing-data.html#adding-and-replacing-the-variables-in-the-analysis), the areas you could drag them to could be confusing, and you shouldn’t have to guess what will happen.
- We made it much faster to get the list of variables when there are lots of them. 🏇 

### 2.25.33 (2016-04-22)

- Fixed: a regression in the web app whereby viewers of datasets could not set or change weights in their datasets.
- CSV export now leaves system-missing cells empty (…having no data), rather than printing `No data`.
- R users can now [work with hidden variables](https://github.com/Crunch-io/rcrunch/blob/master/tests/testthat/test-hide-variables.R) with greater ease.

### 2.25.31 (2016-04-22)

- Many types of cube queries are now much faster than they were. 🚄 
- Because 📅 is a useful thing to sort by, all users can now view and sort their datasets by **start date**, **end date**, **created**, **accessed**, and **modified**.
- Because sometimes exporting data is a useful thing to do, we now provide [csv exports](http://support.crunch.io/crunch/crunch_dataset-properties.html) from dataset properties.
- The web application no longer makes several requests (especially of a `variable/{id}/`) if it doesn’t need to.
- Multiple response variables now can indicate that their items (subvariables) may have varying numbers of valid and missing rows.
- More performance improvements.

### 2.25.26 (2016-04-19)

- The search box (for variables, datasets, all the things) is now more consistently available when it makes sense to search, and hidden when search wouldn’t be as useful. 
- A new parameter `limit=0` for the [`table`](http://docs.crunch.io/#table) endpoint provides basic column metadata faster than any other resource. 
- The Notebooks feature — a hosted Jupyter application — has updated R and Python packages.
- Weight variables are easier to manage (select, apply, and unapply) in the web app.
- Better validation when creating array variables via the api or R.
- Better validation when creating a dataset with metadata; now only the system can defined system categories.
- A new `uniform_basis` attribute of [multiple response variables](http://docs.crunch.io/#multiple-response) lets users indicate that subvariables may have different numbers of valid and missing rows.
- The R package now provides tools to work with DatasetOrders for projects, and improved tools for working with dataset VariableOrders.
- Fixed: “When I create a new variable and return to my previous view, I should be seeing the new variable.”
- Fixed: Exclusions neither fork nor merge. Now they do both.

### 2.25.15 (2016-04-14)

- Fixed: a critical bug whereby the web client couldn’t load some datasets at all due to an inconsistency that should not have stopped it. Now it powers through.

### 2.25.14 (2016-04-14)

- Speed improvement: Looking up [team datasets](http://docs.crunch.io/#team-datasets) could be very slow, so we made it faster. :horse_racing:
- Fixed: Viewers of a dataset cannot circumvent an [Exclusion](http://support.crunch.io/crunch/crunch_creating-exclusions.html) created by editors.
- Fixed: renaming categories of a variable used as the basis of derived variables could fail with a _categorical_ error of questionable _scalar categorical categorical_ grammaticality; now categories can be renamed.
- Fixed: dataset metadata definitions that specified `discarded: true` for categorical array variables didn’t heed that attribute; now arrays can be hidden at import time as documented and as users quite reasonably expected.
- Fixed: when `bin` functions encountered ∞ it could inadvertently convert it to NaN. ∞ is a number, but a rather tedious one to explain to computers. 🤖
- Fixed: _labs_ feature ‘Projects’ created new projects from teams but multiplied datasets by all their versions. Just one, please!


### 2.25.10 (2016-04-13)

- Speed improvement: loading variable order on large new datasets.
- Speed improvement: `/datasets/` was too slow, and is now faster.
- Speed improvement: O hey! so is `/teams/{id}/datasets/`!
- :hourglass: when reverting is no longer a timeout but now actually a revert.
- Likewise :hourglass: when saving a version now saves in some cases where it didn’t before.
- Future speed improvements: finer logging of where slow requests spend their time. We will find you and make you faster.
- Fixed: For a small number of users, and for a very tedious set of reasons, it was possible that appending a dataset would say it worked but was lying. This is no longer possible.
- Fixed: Several containers tried to scroll horizontally in the datasets list and things got chaotic — not as bad as the Republican debates, but out of control.
- Fixed: Renaming categories in a categorical variable on which derived categorical variables were defined no longer gives a mysterious and highly uninformative error about `categorical categorical scalar categorical categorical`. Instead, it renames the category.
- Fixed: A small issue for non-webkit browsers that prevent correct interpretation of a regular expression.
- Fixed: An issue involving filter expressions with missing values of numeric variables.
- Fixed: Numeric summaries that actually had no bounds caused histogram (bin) functions to freak out; now they are reported as bounds for bins (though yes, of course ±∞ means unbounded)

### 2.25.2 (2016-04-11)

- Fixed: Search indexing failed with ‘joined’ datasets.
- Fixed: Exporting the deck of a dataset with a dot in its name had no file type and could try to open with not-a-spreadsheet application. Now the file name always ends in `.xlsx` and the type is set explicitly.

### 22.25.0 (2016-04-11)

- :mega: A significant rearrangement of data storage promises much better performance for some common requests and actions.
- The *tab book* feature is now available for everyone, not just labs users.
- Fixed: doing nothing when clicking on ‘support’ in the app was decidedly unsupportive.

### 2.24.56 (2016-04-06)

- If a dataset has an incorrect `order`, the web client would simply say that things couldn’t be loaded. It now gives a more informative message on the off chance that you can fix the order by other means.
- A new progress module consumes data from the [progress endpoint](http://docs.crunch.io/#progress), used in the context of tab books.
- A considerable efficiency improvement on some frequently accessed endpoints including `datasets`, `variables`, and `users`.
- We optimized storage and culling of exported stuff like spss, csv, and tab books.
- *Labs* users can now organize datasets by the time they last accessed it. Accessing a dataset is recorded by making an empty POST to `datasets/{id}/visit/` (only the web client currently records access).
- Fixed: The web application can no longer be hoisted by its own petard (query cache).
- Fixed: When combining responses, we now offer a more helpful message that all combinations must contain responses.
- Fixed: Date/time encoding could have an incorrect time zone.
- Fixed: When adding categories to the ‘new categorical variable’ builder, you could add more categories than the screen could hold; now you can scroll to actually see them.
- Fixed: Multiple response and categorical array variables in the same ‘new categorical variable’ builder no longer report incorrect summary numbers.
- Fixed: Excel export with categorical arrays didn’t respect the (implicit) row-based percentage direction setting. Now they are the same as what is shown in the application.
- Fixed: profiles.crunch.io no longer redirects elsewhere.
 

### 2.24.45 (2016-03-31)

- A major-version upgrade to a piece of our architecture, and some configuration changes, bring greatly enhanced reliability.
- Tab book export is more accessible in multitable view: now just a menu under “Export” with no right-clicking.
- Fixed: Hidden variables are hidden from search now too, so will not appear as unclickable results in the list.
- Fixed: Once-confusing “percentage direction” settings with categorical arrays no longer invite confusion.
- Fixed: Restoring a version is much faster.
- Better streaming data error reporting is better.
- Fixed: Invalid data streams with duplicate aliases are now actually rejected as invalid.
- Fixed: sometimes search failures were reported to users, rather than to us. We can help!
- The `/table/` endpoint not only respects limits and offsets, it requires them, so you don’t accidentally download GB of data.
- Fixed: restoring a past version could leave a lingering multitable definition from the future. No more.

### 2.24.35 (2016-03-30)

- Speed improvement: Variable entity requests (a very common request, as it happens) are considerably faster.
- Tab books no longer include hidden variables; instead, they just have the variables that you can see and probably expected them to contain.
- The [`/table/` api endpoint](http://docs.crunch.io/#table) now looks more like its dataset-level peers with filters, and will respect offsets and limits. 
- Fixed: making a large change to a variable, such as reordering and renaming thousands of categories, failed with an :hourglass:. Now changes are applied.
- Fixed: Deleting a dataset entity caused a gateway timeout. Now it deletes a dataset. :put_litter_in_its_place: 
- Fixed: It was possible to create a dataset with an invalid variable `order`, but because the order was invalid the dataset couldn’t be displayed. That didn’t seem quite right, so we fixed it.
- Fixed: Histograms or summaries of numeric variables containing infinite or undefined values freaked out and couldn’t even. Now they simply treat those values as missing when constructing bins.

### 2.24.28 (2016-03-28)

- Much more server capacity!
- In addition to SPSS .sav format, the API now can now export a dataset as CSV.
- SPSS export respects the order of the variables in the dataset instead of tossing them in at random.
- You can now choose in a table to show discrete values of numeric variables instead of ranges (bins).
- Likewise, you can change the rollup of datetime variables in a table.
- A plethora of cross-browser issues were addressed by contributor @markrian. We are grateful.
- The variables catalog now contains the information you need to make a typical (‘rolled up’) query for datetime variables.
- Various improvements to icons and dropdown menus
- Search is now much more visible and obvious.
- Streaming clients now receive emails when contents contain errors, so they can put away their :crystal_ball:
- Fixed: if the order of subvariables was changed, appending data afterward resulted in a ‘conflict’. Now, it appends (and in the correct order)
- Fixed: making and reverting savepoints caused a gateway timeout. No more!
- Fixed: the variable organizer wouldn’t let you create the same-named subfolder in two folders. Now it does.
- Fixed: excel export of an analysis containing tabs (3-way tables) assumed that all tabs had the same length and interrupted them to place the following tab. It has been taught not to interrupt.
- Fixed: a bug that prevented the datasets list from scrolling and loading more than the initial 40 datasets.
- Fixed: a bug that prevent the application from loading at all in Internet Explorer. 

### 2.24.0 (2016-03-17)

- **labs** users can now create *tab books* by right-clicking “Export” in “multitable” view. A tab book is an excel workbook with one sheet per variable crossed by the columns defined in the given multitable.
- Streaming data can now be sent keyed by variable alias, not variable id.
- Better monitoring for the email service and for the multiple database servers.
- Speed gains on several very common database requests.
- Improved dataset load time with multiple database servers.
- Increase reliability of large import and append jobs.
- Fixed: left-clicking to export a single multitable sometimes didn’t do anything (failed silently). Now it exports.
- Fixed: refreshing variable cards when the exclusion filter was changed.
- Fixed: "too much data" error when attempting to merge a fork. The amount of data is now just right.
- Fixed: deck exporting didn't give any feedback that it was working and could time out if you clicked it over and over. 
- Fixed: unbinding and rebinding multiple response variables could fail if multiple categories had been indicated as "selected"

### 2.23.130 (2016-03-09)

- On-the-fly filtering!
- When exporting saved analyses that have ad-hoc filters, now we include a description of the filter.
- Performance improvement in dataset appending
- Performance gain in editing categories in array variables.
- Various issues to support third-party UIs
- Fixed: dataset list could look odd if the names of dataset owners were long. Now you can have as long of a name as you want.
- Fixed: when dragging a variable from the sidebar onto a variable card, if the card were short, the drop zone could get cut off.
- Fixed: odd case of SPSS dataset export failing with some combination of public and personal variables.
- Fixed: reordering array subvariables didn't persist the next time the dataset was loaded. Oops. Now it does.
- Fixed: API changes had broken the Pandas dataframe export in pycrunch.
- Fixed: another issue in merging forks
- Fixed: better validation and feedback when PATCHing the dataset catalog
- Fixed: an issue that caused delays in loading datasets when multiple database servers were deployed. Now they don't fight with each other.

### 2.23.115 (2016-03-01)

-