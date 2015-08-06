To start the application you first need to build the .jar from the sources. A tutorial on how to do that is provided [here](https://github.com/Braincoke/FSDiff/wiki/Building).

Once you have built the project, you should have the following items in your distribution folder:

    + dist
        | + lib
             | + jdom
             | -- controlsfx-8.40.9.jar
        | -- FSDiff.jar

Note that the `jdom` and `controlsfx` libraries are two dependencies of FSDiff and they must be in a folder named `lib`. The folder `lib` itself must be located as shown above, i.e. in the directory containing the jar `FSDiff.jar`.

Once everything is in place, you can double-click the file `FSDiff.jar` and the welcome screen should appear.

**Note:** FSDiff was built on jdk1.8_40, so you need to have Java 8 update 40 or later to run the program.
