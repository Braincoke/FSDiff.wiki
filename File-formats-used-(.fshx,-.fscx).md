FSDiff does not really defines new file formats. 
* A `.fshx` file is a save of a file system hash in XML format.
* A `.fscx` file is a save of the comparison of two file system snapshots in XML format.
* fshx stands for "File System Hash XML", and fscx for "File System Comparison XML".

As of today there are no DTDs for the formats defined, and I do not plan on creating some. However the class `FSXmlHandler.java` is in charge of loading and saving the files and should provide enough information on how the files are built.
