## NOTE: New Feature Under Development
If you are using this add-in with a `.git` repository like GitHub or GitLab, you may be interested in enabling a deeper git integration. Out of the box, this add-in uses the file modified date/time to determine when to export an object when the Fast Save option is turned on. The Advanced git Integration allows the add-in to interact with the actual git commits to determine which files have changed. Furthermore, it allows a Merge Build to integrate changes directly into a working database instead of needing to rebuild the entire application from source each time. See [#81](https://github.com/joyfullservice/msaccess-vcs-integration/issues/81) for more discussion on the development of this feature.

Because this tighter integration can result in files being overwritten or replaced, it is very important that you understand how to use this functionality works.

# SPECIFICATION
This outlines the intended functionality of the software in regards to the Export and Import of source files with the Advanced Git Integration option turned on.

A guiding principle here is that we are using GitHub Desktop, SourceTree, or other git management tool to handle commits, pushes and pulls to the remote repository.

Export Source:
-------------

- After running an export, a list of the modified files would be retrieved by git, and a .json file created that records the modified dates of the changed files _at the time of the export_. The exported files may be overwritten on subsequent exports, as long as the date matches, and the head commit has not changed.
- To keep from overwriting changes in the source files, an export can _only_ be performed when there are _no uncommitted changes_ in the source files folder, other than code exports (see above). Any existing changes to source files must be discarded, stashed or committed first.
- If uncommitted source changes are found, the developer will need to either discard or stash them, or perform a merge build before proceeding with an export.
- When exporting, with _Fast Save_ on, only objects that have changed between the last export date, and the last commit date in the repository are exported. This should give us a very fast export.
- Certain types of changes are ignored when writing files, such as changes in the VCS version in .json header sections, and some properties that may frequently change.

Merge Build:
-------------

- Database objects would be replaced from source files when the git file diff indicates that the file has changed between the head commit of the last build, and the current head commit, including any uncommitted changed files.
- Database objects would be added when they exist only in source files.
- Database objects would be removed when they no longer exist in source.


Use Cases:
---------

**Primary Development in Microsoft Access**
Periodic exports to source gives the developer a chance to review the changes and commit them to git. Changes made since the last merge build would continue to be exported (but probably not flagged as changed in git) until the next merge build is performed. 

**Collaborative Development in Microsoft Access**
Differences in the source files and database objects would need to be resolved at the source file level, then a merge build performed before source could be exported.

**Primary Development in Source Files**
Periodic merge builds would keep the Access objects up to date with the latest changes made in the source files.

***

This PRELIMINARY specification was last updated November 18, 2020

