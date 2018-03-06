The creekNet software can 'push' readings to a MAZI Portal Server, but the process is quite obtuse. As a background the MAZI server software assumes the presence of a file called '/root/back-end/mazi-sense.sh' This in turn will enumerate the directory '/root/back-end/lib' looking for files matching *.py. Each of these Python file relates to one sensor and will typically take parameters as:

* --detect
* --help
* -t

The Python files are expected to print out the readings to strdout. The mazi-sense.sh script colelcts these values and writes them to the database. 


