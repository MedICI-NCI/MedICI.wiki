### Create a Windows Azure Ubuntu Virtual Machine

1. Login to Windows Azure [Management Portal](http://manage.windowsazure.com/)
2. Go to VM Screen, select "+ NEW" from the lower left corner of the screen
3. On the pane that appears select, Compute -> Virtual Machine -> Quick Create

        DNS Name: pick something unique and memorable
        Image: Ubuntu Server 13.04
        New Password/Confirm: provide a good password for the azureuser
        Region/Affinity Group: West US
    => Click Create a virtual machine

4. Once your virtual machine is created, select it from the VM screen
5. Go to the Endpoints menu

    (+ Add) an Endpoint at the bottom of the screen

        Provide the following information
            Name: HTTP
            Public Port: 80
            Private Port: 8000

5. Restart the VM from the management console

    Troubleshooting note: You may get a message that Endpoint was successfully created but restart failed. In this case, go back to Dashboard (Management Console) and click Restart. In some cases, multiple attempts may be required. 

    At this point, it appears that a restart is not mandatory to continue with configuration.

6. Now you can login to it and start configuring things
7. Login to your VM via ssh as: azureuser <password provided at vm build - Step 3)
8. Things to do once you're in Ubuntu

    1. sudo apt-get update
        1. enter password (azureuser password from Step 3)
    2. sudo apt-get upgrade -y
    3. sudo apt-get install git python-pip -y
    4. sudo pip install virtualenv

### Install Prerequisites

Install Python 2.7. For current Debian-based Linux distributions (such as Ubuntu), BSD and Mac Python 2.7 is usually installed. However Redhat-based Linux distributions, such as RHEL and CentOS, are sometimes behind the curve and do not have Python 2.7. As of this writing, CentOS 6.4 is at Python 2.6, which is well on its way to EOL. Python 2.6 may work, but code will be written with 2.7 and 3.3+ in mind. Below are instructions for Ubuntu Linux 13.04+.

1. Install [PIP](https://pypi.python.org/pypi/pip).

   `sudo apt-get install python-pip`

1. Install virtualenv.

   `sudo apt-get install python-virtualenv`

1. Install [Git](http://git-scm.com/download/linux).

   `sudo apt-get install git`

1. Install the prerequisites for [MySQL-Python](http://mysql-python.blogspot.no/2012/11/is-mysqldb-hard-to-install.html).

   `sudo apt-get install build-essential python-dev libmysqlclient-dev`

