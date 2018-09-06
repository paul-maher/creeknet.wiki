If you need to directly view the data files or for debugging and diagnosis you can connect remotely to the collector unit and establish a remote command line using SSH. If you are using a Linux computer, SSH is is built-in command. If you are using a Windows computer then you can install the most excellent free PUTTY program:

[Putty Download](https://www.putty.org/)<link>

and run that to make your remote connection. Note that connecting remotely is a bit like writing a letter to 
someone in a block of flats so you need the name (username), the address (IP address) and the flat number (port number) 
to make the connection, oh and yes you will need the password :)

### Connection from Inside a local network
If you are connecting locally, i.e. your computer is on the same WiFi router (either wired or wireless) that
the collector is connected to then you will need:

1. Local IP address of the collector.
This can be a bit tricky to establish. A utility to make this easier is in development (September 2018).
2. Local port number.
By default this is 22.
3. The user name.
Talk to the person that did the installation
4. Password.
Talk to the person that did the installation

### Connection from Outside a local network
If you are connecting remotely, i.e. your computer is not on the same on the same WiFi router
then you will need:

1. Remote IP address of the collector
This can be a bit tricky to establish. A utility to make this easier is in development
2. Local port number.
By default this is 22. But your network administrator may have changed it. As you will be connecting through a network router, a route needs to be established beforehand using a technique called 'port forwarding'. Hopefully your network admin will have done this for you. Generally it is considered bad practice to use port 22 as it is 'well known' and will be the first port hackers will use to try and get access to your system. Typically we have used port 1922 or port 2022 instead (but don't tell the hackers;)
3. The user name.
Talk to the person that did the installation
4. Password.
Talk to the person that did the installation

### Accessing the Data files
The log files are in a separate directory so change into that directory using:

    cd ~/development/1wtemp/logs

List the files using this command

    ls -alh

And view the file using one of:

    more CREEK01-2018-09-06.csv
    tail CREEK01-2018-09-06.csv

### Accessing the Trace files
The trace files are in a separate directory so change into that directory using:

    cd ~/development/1wtemp/trace

List the files using this command

    ls -alh

And view the files using something along the lines of:

    more creeknettrace.log
    tail  creekupload.log

### Shutting Down / Stopping the collector
To stop the collector use the command:

    sudo shutdown now

Once it is shutdown you will need to remove and restore power to get it going again so beware of this command if there is no one at the remote site that can do that for you.

### Restarting
If for any reason you need to restart the collector unit use the command:

    sudo reboot now

It should typically reboot in under a minute and the collection process will start automatically. 
