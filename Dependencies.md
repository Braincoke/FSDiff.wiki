FSDiff is a JavaFX application using the following dependencies:

* JRE8u40 (Java 1.8.0_40)
* ControlsFX
* JDOM

For the moment these dependencies are included in the source-code hosted on GitHub, but in the future they should be managed by Ivy.

## JRE8u40

FSDiff was built using the JDK8u40 and uses features of this update. To build, and use FSDiff you should use this version of Java or an earlier one.

## ControlsFX

ControlsFX is used to provide many features of FSDiff: the breadcrumb bar, text fields with validation support, font awesome integration...

## JDOM

JDOM is used to save files as XML. The `.fshx` and `.fscx` are created thanks to JDOM, and loaded thanks to the same library.
