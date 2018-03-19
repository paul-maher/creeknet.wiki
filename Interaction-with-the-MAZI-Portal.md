The creekNet software can 'push' readings to a MAZI Portal Server, but the process is quite obtuse. As a background the MAZI server software assumes the presence of a file called '/root/back-end/mazi-sense.sh' This in turn will enumerate the directory '/root/back-end/lib' looking for files matching *.py. Each of these Python file relates to one sensor and will typically take parameters as:

* --detect
* --help
* -t (for temperature)

The Python files are expected to print out the readings to stdout. The mazi-sense.sh script collects these values and writes them to the database. 

In the context of the creekNet data collectors the mazi-sense.sh files is installed locally. It is invoked from within the creekNet program using the following options:

    sudo bash /root/back-end/mazi-sense.sh -n creekrdr1 -t --store -D " + <mazi-server-ip>

This will cause the script to invoke the file called /root/back-end/lib/creekrdr1.py and take the value that it writes to stdout and write it into the remote MySQL database on the MAZI server.

Remember that the -n option, is the name of a sensor so a .py file with the same name must exist in /root/back-end/lib. The sensor must take exactly one reading and print the value to stdout. For the creekNet software each of these files is identical and reads its values from the configuration JSON file so they are actually symbolic links to one file.

The decision whether or not to write a value to the MAZI server, and which parameter will be passed onto the -n option of mazi-sense.sh is controlled in the configuration JSON file. Note that the software will attempt to ping the MAZI server on on the address specified in the 'maziServerAddress' parameter in the configuration file. If no ping response is received it will abandon the attempt and the 'mazi-sense.sh' script will not be run. 


