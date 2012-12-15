Before attempting to install MASTER, ensure you have version 1.6 or later of the [Java runtime environment](http://www.java.com/en/download/index.jsp) available on your computer.  Then, to install MASTER, simply download the compressed archive containing the most recent binaries and extract the contents into a new directory.  How you proceed from this point depends on the operating system that your computer is running.

GNU/Linux
---------

1. Change into the directory containing the expanded archive.

2. Ensure the bash script master_linux.sh is executable by invoking
`chmod a+x master_linux.sh`

3. Create a symbolic link to this script from a sensible location in your path.  For example, a popular location is /usr/local/bin in which case you'd use
`ln -s master_linux.sh /usr/local/bin/master`

MASTER can then be invoked from the command line as
`master [XML file]`

OS X
----

Follow the instructions as for GNU/Linux above.  Additionally, you may be able to invoke Hamlet by double-clicking on MASTER.jar.  XML simulation files can then be loaded by selecting them using the displayed dialog box.

Windows
-------

The best way to run MASTER under windows is to follow the OS-agnostic directions below.  Additionally, it may be possible to double-click on the MASTER.jar file as for OS X.  Additional execution options will be made available in the near future.

OS-agnostic
-----------

You should be able to run MASTER regardless of the operating system you're running by directly invoking the Java virtual machine with the following command:

`java -jar MASTER.jar [Hamlet XML file]`

If no XML file is supplied, a dialog box will be displayed allowing you to select one.