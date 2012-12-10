Before attempting to install Hamlet, ensure you have version 1.6 or later of the [Java runtime environment](http://www.java.com/en/download/index.jsp) available on your computer.  Then, to install Hamlet, simply download the compressed archive containing the most recent binaries and extract the contents into a new directory.  How you proceed from this point depends on the operating system that your computer is running.

GNU/Linux
---------

1. Change into the directory containing the expanded archive.

2. Ensure the bash script hamlet_linux.sh is executable by invoking
`chmod a+x hamlet_linux.sh`

3. Create a symbolic link to this script from a sensible location in your path.  For example, a popular location is /usr/local/bin in which case you'd use
`ln -s hamlet_linux.sh /usr/local/bin/hamlet`

Hamlet can then be invoked from the command line as

`hamlet [XML file]`

OS X
----

Follow the instructions as for GNU/Linux above.  Additionally, you may be able to invoke Hamlet by double-clicking on Hamlet.jar.  XML simulation files can then be loaded by selecting them using the displayed dialog box.

Windows
-------

The best way to run Hamlet under windows is to follow the OS-agnostic directions below.  Additionally, it may be possible to double-click on the Hamlet.jar file as for OS X.  Additional execution options will be made available in the near future.

OS-agnostic
-----------

You should be able to run Hamlet regardless of the operating system you're running by directly invoking the Java virtual machine with the following command:

`java -jar Hamlet.jar [Hamlet XML file]`

If no XML file is supplied, a dialog box will be displayed allowing you to select one.