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
