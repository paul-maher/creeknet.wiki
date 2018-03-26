Setting up API access to Google drive is a fiddly process, and well documented by Google. It also is subject to change so I have not attempted to document it here. It also only needs doing once, and its already done, so all you need are the libraries and the file containing the encrypted credentials 

### Install Prerequisites

Run the following commands to install the necessary Python libraries

    sudo apt-get install  python-httplib2
    sudo pip install -t lib google-api-python-client
    sudo pip install --upgrade google-api-python-client (not always necessary)

### Install Credentials file

If the credentials directory doesn't exist, create it:

    mkdir /home/pi/.credentials

Copy the credentials file to allow access to the creeknetdata Google drive account

    /home/pi/.credentials/drive-python-quickstart.json

### Upload files to Google drive

The Python file creekupload.py can then be used to upload the log files to Google drive. Use the command

    python creekupload.py

Note that it will not upload files that are already there, and will not upload today's file as it is assumed it is not complete. If any files are ellegible then you will see them on automatically Google drive. You need to log on using the account creeknetdata@gmail.com. The files can then be downloaded from anywhere in the world, or shared with any other Google users as required.

### Set up automatic uploads

To set the upload to run automatically every day, add an entry to the crontab file. Run the command

    sudo crontab -e

And add this to the end of the file:

   TODO

