Temperature values read from the sensors are written to a series of logging files in a CSV format. The configuration file defines the sensors to be read ('enabled': true/false) and the header to be written to the CSV files ('description'). By default the software creates a new file on the first time of writing each day, so each file will hold one days of data. The 'delay' configuration setting defines how often the sensors are read and therefore how many readings are in each daily file. 

A typical log file will look like:

    Date,Time,2M-Depth,5M-Depth,7M-Depth,12M-Depth
    13/03/2018,18:24:07,17.25,27.00,17.44,17.25
    13/03/2018,18:25:13,17.25,28.19,17.44,17.25
    13/03/2018,18:26:20,17.31,28.50,17.44,17.25
    13/03/2018,18:27:26,17.31,28.44,17.44,17.25
    13/03/2018,18:28:32,17.31,28.19,17.50,17.25

The log file name is based on the configuration setting 'gcuid' and the date/time. For example:

    GCU001-2018-02-24.csv  
    GCU001-2018-02-27.csv  
    GCU001-2018-03-02.csv  

