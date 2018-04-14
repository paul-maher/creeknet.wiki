# Project Overview

This is the home page for the creekNet environmental data collection project. The project leverages low cost, easy to source parts to build a reliable and robust environmental monitoring station. The project build on the power and flexibility of the Raspberry Pi as the glue to combine the components together. 

The vision is to enable citizen science, to quickly, simply and reliably put data in the hands of the people that need it: botanists and other scientists, students, and members of the local community.

There are basically three targets: (1) data collection; (2) data storing; and (3) data surfacing. the goal always is to make this as simple as possible for the end users. 

The collection process typically uses a selection of low cost simple sensors such as a 1-wire temperature sensor. The creekNet software will periodically collect values from the sensors and record the values as entries into a local CSV file. If a local MAZI portal server is available the software can be configured to commit sensor readings to its database. A separate task can also copy the data files to a protected Google drive area where they can be shared for consumption by various interested stakeholders. 




