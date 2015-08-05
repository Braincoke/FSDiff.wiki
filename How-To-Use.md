FSDiff original purpose was to allow the comparison of two snapshots of a file system, hence the name FSDiff.

As of today, you can only compare the following items:
* Disks
* Directories

If you wish to compare image files (.raw, .img, .dd ...) you can always use [OSFMount](http://www.osforensics.com/tools/mount-disk-images.html) on Windows to mount the image then select the disk or directory from FSDiff user interface.

<div id="Starting" />
# Starting the application

To start the application you first need to build the .jar from the sources. A tutorial on how to do that is provided here.

Once you have built the project, you should have the following items in your distribution folder:

    + dist
        | + lib
             | + jdom
             | -- controlsfx-8.40.9.jar
        | -- FSDiff.jar

Note that the `jdom` and `controlsfx` libraries are two dependencies of FSDiff and they must be in a folder named `lib`. The folder `lib` itself must be located as shown above, i.e. in the directory containing the jar `FSDiff.jar`.

Once everything is in place, you can double-click the file `FSDiff.jar` and the welcome screen should appear.

**Note:** FSDiff was built on jdk1.8_40, so you need to have Java 8 update 40 or later to run the program.

<div id="Formats" />
# File formats used by FSDiff (.fshx, .fscx)

FSDiff does not really defines new file formats. 
A `.fshx` file is a save of a file system hash in XML format.
A `.fscx` file is a save of the comparison of two file system snapshots in XML format.
fshx stands for "File System Hash XML", and fscx for "File System Comparison XML".

As of today there are no DTDs for the formats defined, and I do not plan on creating some. However the class `FSXmlHandler.java` is in charge of loading and saving the files and should provide enough information on how the files are built.

<div id="Welcome_screen" />
# The welcome screen

The welcome screen displays three possibilities to the user:

1. Create a new comparison project
2. Create one or multiple new file system hash files.
3. Open a saved project

<p align="center">
<img src="https://github.com/Braincoke/FSDiff-Wiki-Resources/blob/master/images/WelcomeScreen.PNG" height="400"/>
</p>

### New comparison project

If the user selects that option, he will be asked to give an input for the reference file system (that is to say the input used as a base in the comparison) and another input for the compared file system (it speaks for itself).

Once the user has done that, the hashes will be computed if necessary and the comparison will be produced. The result of the comparison can be analysed in the Comparison interface.

### New file system hash

The user can choose a file system (which is really a directory for the moment) and generate the corresponding `.fshx` file, holding the hashes of every file in the directory.
This option provides the ability to queue he generation of multiple file systems.

### Open

Here you can load an existing `.fscx` file. That will directly load the Comparison interface.

<div id="New_comparison" />
# New comparison project

If you chose to start a new comparison project, the first thing that will be asked of you is to fill in the project name and output directory. The project will later be saved in a `.fscx` named as the project and placed in the output directory.

<p align="center">
<img src="https://github.com/Braincoke/FSDiff-Wiki-Resources/blob/master/images/new_comparison/NewComparisonProject_01.PNG" height="400"/>
</p>

You are then required to specify the reference file system to use. You can either specify an existing `.fshx` file, or a directory (in which case the directory will have to be hashed first).

<p align="center">
<img src="https://github.com/Braincoke/FSDiff-Wiki-Resources/blob/master/images/new_comparison/NewComparisonProject_02.PNG" height="400"/>
</p>

Once you have done that you have to repeat the operation for the compared file system. You can then click on the "Next" button. If you have selected at least one input of the type "Logical disk or directory" you will be presented this interface that lets you know the progress of the hash generation:

<p align="center">
<img src="https://github.com/Braincoke/FSDiff-Wiki-Resources/blob/master/images/new_comparison/Hash generation.gif"  height="400"/>
</p>

When the generation is finished you will be redirected to the comparison interface.

<div id="New_hash" />
# New file system hash

If you chose to hash some file systems you will be presented the following interface:


<p align="center">
<img src="https://github.com/Braincoke/FSDiff-Wiki-Resources/blob/master/images/new_hash/Hash_init.PNG" height="400"/>
</p>

The `+` button allows you to add a project, the "pencil" button to edit an existing project and the `-` button to remove and existing project from the list of projects.

A project is made of:

* An input type (currently only "Logical disk or directory" is supported)
* An input source (the disk or directory you wish to hash)
* A project name (that will be used as a file name when saving the `.fscx`)
* An output directory (where the `.fscx` will be saved)

If you click the `+` button, you will be shown the following window, that lets you enter all of these parameters.

<p align="center">
<img src="https://github.com/Braincoke/FSDiff-Wiki-Resources/blob/master/images/new_hash/Hash_adding.PNG" height="400"/>
</p>

When you have added at least one project, you can select it in the table to edit it (by clicking on the pencil button) or to delete it (`-` button). Note that a context menu is also available.
You can click on the `+` button located in the header of the table (see below, next to "Input path") to customize which columns to display in the table.


<p align="center">
<img src="https://github.com/Braincoke/FSDiff-Wiki-Resources/blob/master/images/new_hash/Hash_sample_data.PNG" height="400"/>
</p>

You can the click on the "Start" button to launch the hash generation. You will be prompted the same interface as seen previously in "New Comparison Project". This interface lets you know which file system is currently being hashed, and the progress of the hash generation.


<p align="center">
<img src="https://github.com/Braincoke/FSDiff-Wiki-Resources/blob/master/images/new_comparison/NewComparisonProject_04.PNG" height="400"/>
</p>

<div id="Comparison_interface" />
# Comparison interface

Whether you opened an existing project or created a new one, you will eventually see the comparison interface.

<p align="center">
<img src="https://github.com/Braincoke/FSDiff-Wiki-Resources/blob/master/images/comparison_interface/ComparisonInterface_annotated_01.png" height="400"/>
</p>

### Search field and search results

The search field allows you to filter files. At the moment no regular expression filtering is implemented. The search will filter files containing the search term in their path. To apply the filter, press enter.

For example if you search the term `documents`, the search listing could output the following files:
* C:\Users\Braincoke\**documents**\github.txt
* home/braincoke/documents/github.txt
* C:\Program Files (x86)\Java\lib\javafx\documents.xml

In addition to the search term, you can filter matched, modified, deleted and created files. To do so click on the filter icon in the search field and check the status you would like to see displayed in the results.

Note that if the search field is empty, pressing Enter will have the effect to select all files and pass them to the status filter. For instance, an empty search field with the "Matched" and "Created" status filters checked will display every "Matched" and "Created" file.

### Breadcrumbs

The breadcrumbs is updated whenever you double-click on a file or a directory in the explorer tab, or in the search results listing. The breadcrumbs allows you to quickly see the path of the selected file.

### Explorer tab

On the left hand side of the window you have the explorer tab and the project tab. The explorer tab allows you to browse the comparison.

In front of each directory in the explorer tab you will see at least one coloured circle. This circle indicates the status of the directory. A directory can have multiple statuses and they can be:
* Matched (grey circle)
* Modified (golden circle)
* Created (green circle)
* Deleted (red circle)

For instance a directory with the "Created" circle indicates that this directory holds a file (which can be in a subdirectory) that was created. If you put your mouse on the circle, it will expand into a pill showing the number of created files that the directory contains.

A file has only one status and you can see it with the coloured square displayed next to the file name.

### Project tab

This tab displays information about the hashed file systems and the comparison. You can open this tab by clicking on the tab named "Project Tab".

### Content viewer

The content viewer is placed just below the search results listing. It has two tabs: "Hex" and "Strings". The "Hex" tab displays the hexadecimal dump of the selected file. The "Strings" tab displays the output of the file run through the "strings" command, i.e. it will look in the hexdump for ASCII and UNICODE characters next to each other.

**IMPORTANT NOTE**: The hex viewer and the Strings viewer are still features in development.