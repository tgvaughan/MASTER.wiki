Before attempting to install Hamlet, ensure you have version 1.6 or later of the [Java runtime environment](http://www.java.com/en/download/index.jsp) available on your computer.  Then, to install Hamlet, simply download the compressed archive containing the most recent binaries and extract the contents into a new directory.  How you proceed from this point depends on the operating system that your computer is running.

Linux
-----

1. Change into the directory containing the expanded archive.

2. Ensure the bash script hamlet_linux.sh is executable by invoking
chmod a+x hamlet_linux.sh

3. Create a symbolic link to this script from a sensible location in your path.  For example, a popular location is /usr/local/bin in which case you'd use
ln -s hamlet_linux.sh /usr/local/bin/hamlet

Hamlet can then be invoked from the command line as

hamlet [XML file]

OS-agnostic
-----------

Running Hamlet from Linux simply involves invoking the Java virtual machine with the following command

java -jar Hamlet.jar [Hamlet XML file]

If no XML file is supplied, a dialog box will be displayed allowing you to select one.