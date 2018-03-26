Setting up API access to Google drive is a fiddly process, and well documented by Google. It also is subject to change so I have not attempted to document it here. It also only needs doing once, and its already done, so all you need are the libraries and the file containing the encrypted credentials 

### Install Prerequisites

Run the following commands to install the necessary Python libraries

    sudo apt-get install  python-httplib2
    sudo pip install -t lib google-api-python-client
    sudo pip install --upgrade google-api-python-client (not always necessary)

### Install Credentials file

If the credentials directory doesn't exist, create it:

    mkdir /home/pi/.credentials

Copy the credentials file to allolow access to the creeknetdata Google drive account

    /home/pi/.credentials/drive-python-quickstart.json
