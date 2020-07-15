# Using Version Control System

In the process of developing a more complex Microsoft Access database, you may find yourself wondering what changed when, or how you are going to collaborate with other developers. That's what this system was designed for. It basically exports your Access database into individual files representing the various tables, queries, forms, etc... in such a way that you can easily compare changes or revisions in the development process. Let's consider a couple use cases:

## Export and Save
For some developers, they simply want to **track the progress** of their work on a database system over time. Using this Version Control System, you can simply **export** the project to source files, then commit those changes to GitHub (or other versioning system). If you are looking for something simple, GitHub Desktop provides a nice user interface for working with a GitHub/GitLab repository.

## Collaborative Development
In other cases you might have a team of developers that are simultaneously working on the same Microsoft Access Database system. This Version Control System allows developers to work independently on their own copies of the database, **exporting** and **committing** changes to a repository. Changes are reviewed and **merged at a source file level**, and then the database is **built** from the source files to combine all the changes together.

_Note: This aspect of building the database from source files is still under development._

# Options

The options dialog can be opened from the main screen by click the `Options` button.

[[img/options-general.jpg]]

## General

 * **Export Folder** - I like to keep this relative to the project, but it can be customized here.
    * *[Blank]* - Use default name of `/[database.accdb].src`, i.e. `/Test.accdb.src`
    * *Relative Path* - Prefix folder name with a backslash. For example, to export source into a subfolder called `Source`, you would enter `\Source` in this box.
    * *Absolute Path* - You may also use a full path name to a folder. I.e. `W:\Git\Projects\Vehicles Database`
    
 * **Show Detailed Output** - Show more verbose messages while running.
 * **Include VBE** - Access objects are always exported, and include the VBA code. This option gives you the ability to also export the VBE objects, which can be helpful if you are dragging and dropping these files to other projects, or importing as VBE objects.
 * **Fast Save** - Major performance gain with small changes to large projects. This attempts to only export the objects that have changed since the last export. This especially helps to not have to export forms and reports if they have not changed.
 * **Save Print Vars** - Saves a copy of the print variables, such as custom printer settings used in reports.
 * **Save Query SQL** - In addition to the Access object, this option exports a copy of just the SQL code from queries. I find this much more readable than the source of the Access Object when reviewing what I actually changed on the SQL side. (The Access object includes other information relating to the layout of the query designer.)
 * **Save Table SQL** - In addition to the Access object, this creates a SQL statement like what you would use to create the table. Here again I find this easier to see at a glance what changed in the actual structure of the table between versions.
 * **Save Table** - Includes a copy of the table data in the export. Normally you are just exporting the object definitions, but in some cases you may want data from some of the tables as well. Repeat this option for each table for which you want to save data.

