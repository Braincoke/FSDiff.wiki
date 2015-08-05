FSDiff original purpose was to allow the comparison of two snapshots of a file system, hence the name FSDiff.

As of today, you can only compare the following items:
* Disks
* Directories

If you wish to compare image files (.raw, .img, .dd ...) you can always use [OSFMount](http://www.osforensics.com/tools/mount-disk-images.html) on Windows to mount the image then select the disk or directory from FSDiff user interface.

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


# File formats used by FSDiff (.fshx, .fscx)

FSDiff does not really defines new file formats. 
A `.fshx` file is a save of a file system hash in XML format.
A `.fscx` file is a save of the comparison of two file system snapshots in XML format.
fshx stands for "File System Hash XML", and fscx for "File System Comparison XML".

As of today there are no DTDs for the formats defined, and I do not plan on creating some. However the class `FSXmlHandler.java` is in charge of loading and saving the files and should provide enough information on how the files are built.

# The welcome screen

The welcome screen displays three possibilities to the user:

1. Create a new comparison project
2. Create one or multiple new file system hash files.
3. Open a saved project

### New comparison project

If the user selects that option, he will be asked to give an input for the reference file system (that is to say the input used as a base in the comparison) and another input for the compared file system (it speaks for itself).

Once the user has done that, the hashes will be computed if necessary and the comparison will be produced. The result of the comparison can be analysed in the Comparison interface.

### New file system hash

The user can choose a file system (which is really a directory for the moment) and generate the corresponding `.fshx` file, holding the hashes of every file in the directory.
This option provides the ability to queue he generation of multiple file systems.

### Open

Here you can load an existing `.fscx` file. That will directly load the Comparison interface.

