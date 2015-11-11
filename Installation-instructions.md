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

1. Install Python 2.7. For current Debian-based Linux distributions (such as Ubuntu), BSD and Mac Python 2.7 is usually installed. However Redhat-based Linux distributions, such as RHEL and CentOS, are sometimes behind the curve and do not have Python 2.7. As of this writing, CentOS 6.4 is at Python 2.6, which is well on its way to EOL. Python 2.6 may work, but code will be written with 2.7 and 3.3+ in mind. Below are instructions for Ubuntu Linux 13.04+.

    `sudo apt-get install python2.7 python2.7-dev python-virtualenv`

1. Install [PIP](https://pypi.python.org/pypi/pip).

   `sudo apt-get install python-pip`

1. Install virtualenv.

   `sudo apt-get install python-virtualenv`

1. Install [Git](http://git-scm.com/download/linux).

   `sudo apt-get install git`

1. Install the prerequisites for [MySQL-Python](http://mysql-python.blogspot.no/2012/11/is-mysqldb-hard-to-install.html).

   `sudo apt-get install build-essential python-dev libmysqlclient-dev`

   `pip install MySQL-python`

### Create storage containers.

In order to test uploading and running bundles in CodaLab, you will need to have a [Windows Azure storage account](http://www.windowsazure.com/en-us/pricing/details/storage/ "Windows Azure storage account"). Once you have set up your Azure account, log on to the [Azure Portal](https://manage.windowsazure.com/) and follow the steps in this section.


1. Log on to the [Azure Portal](https://manage.windowsazure.com/).
1. In the left pane, click **Storage**.
1. Select your storage account.
1. At the bottom of the dashboard, click **Manage Access Keys**. Copy your access keys, you'll need them later.
1. At the top of the dashboard page, click **Containers**.
1. At the bottom of the Containers page click **Add**.
1. Create a new container named "bundles". Set the **Access** to "Private".
1. Add another container named "public". Set the **Access** to "Public Blob".

## Add a service bus namespace

1. Install [azure-cli](https://azure.microsoft.com/en-us/documentation/articles/xplat-cli/)
1. From azure-cli `sb namespace create <name> <location>` where `<location>` can be "West US"
1. Log on to the [Azure Portal](https://manage.windowsazure.com/).
1. In the left pane, click **Service Bus**.
1. Select the service bus you just created.
1. At the top of the screen click **Queues**.
1. Click **Create a new queue**.
1. Click **Quick Create** and create a new queue named "compute".
1. Click **Create A New Queue**.
1. At the bottom of the screen, click **New**, and create another queue named "response".
1. In the left pane, click **Service Bus**.
1. At the bottom of the page, click **Connection Information**.
1. Copy the following connection information:
    - Namespace name
    - Default issuer
    - Default key

### Create a local configuration file

1. Open your local configuration file (`local.py`). If there is no `local.py`, save a copy of `local_sample.py` named `local.py` in the same directory.
1. In the `Azure storage` section, enter your Azure account details:
    ```
    DEFAULT_FILE_STORAGE = 'codalab.azure_storage.AzureStorage'
    AZURE_ACCOUNT_NAME = "<enter name>"
    AZURE_ACCOUNT_KEY = '<enter key>'
    AZURE_CONTAINER = '<enter container name>'
    
    PRIVATE_FILE_STORAGE = 'codalab.azure_storage.AzureStorage'
    PRIVATE_AZURE_ACCOUNT_NAME = "<enter name>"
    PRIVATE_AZURE_ACCOUNT_KEY = "<enter key>"
    PRIVATE_AZURE_CONTAINER = "<enter container name>"
    
    BUNDLE_AZURE_CONTAINER = "<enter the name of your bundle container>"
    BUNDLE_AZURE_ACCOUNT_NAME = PRIVATE_AZURE_ACCOUNT_NAME
    BUNDLE_AZURE_ACCOUNT_KEY = PRIVATE_AZURE_ACCOUNT_KEY
    ```

1. In the `Service Bus` section, enter your service bus connection information:
    ```
    SBS_NAMESPACE = '<enter the name of your service bus>'
    SBS_ISSUER = 'owner'
    SBS_ACCOUNT_KEY = '<enter value for 'default key'>'
    ```

**Important:** Do not change the values for `DEFAULT_FILE_STORAGE` and `PRIVATE_FILE_STORAGE`, as these parameters contain the name of the Python class which implements the Azure storage back-end for Django.

### Create a local compute configuration file

1. Open `codalab/codalab/codalabtools/compute/sample.config`.
1. Save a copy of `sample.config` named `.codalabconfig` in the same directory.
1. Open `.codalabconfig`.
1. In the `compute-worker` section, enter the configuration settings for the storage account and the compute queue.

    ```
    compute-worker:
        azure-storage:
            account-name: "your account name"
            account-key: "your account key"
        azure-service-bus:
            namespace: "your namespace"
            key: "your secret key"
            issuer: "owner"
            listen-to: "name of queue"
        local-root: "D:\\Temp"
    ```

## Enable CORS (Cross-origin resource sharing) on Blob Storage
In order to work with competitions and bundles in your local development environment, you will need to manually enable Cross-origin resource sharing (CORS). CORS is a mechanism that allows many resources on a web page to be requested from another domain outside the domain the resource originated from. Web Browsers commonly apply same origin restriction policy to network requests. CORS relaxes these restrictions allowing domains to give each other permissions for accessing each other's resources. CORS is supported for Blob, Table and Queue services and can be enabled for each service using [Azure SDK for python](http://azure.microsoft.com/en-us/documentation/articles/python-how-to-install/).

1. Make sure you have a valid management certificate to connect to the Service Management endpoint. This tutorial explains how to create a certificate and upload it to the Azure management portal: [http://azure.microsoft.com/en-us/documentation/articles/cloud-services-python-how-to-use-service-management/](http://azure.microsoft.com/en-us/documentation/articles/cloud-services-python-how-to-use-service-management/). 

1. Open `codalab\scripts\cors-enable.py` in a text editor, and update `account_name` and `account_key` with the account name and key for your blob storage account:

    ```
    import sys
    import yaml
    from os.path import dirname, abspath
    # Add codalabtools to the module search path
    sys.path.append(dirname(dirname(abspath(__file__))))
    
    from codalabtools.azure_extensions import (Cors,CorsRule,set_storage_service_cors_properties)
    
    account_name = "<your blob storage account name>"
    account_key = "<your blob storage account key>"
    cors_rule = CorsRule()
    cors_rule.allowed_origins = '*' # this is fine for dev setup
    cors_rule.allowed_methods = 'PUT'
    cors_rule.exposed_headers = '*'
    cors_rule.allowed_headers = '*'
    cors_rule.max_age_in_seconds = 1800
    cors_rules = Cors()
    cors_rules.cors_rule.append(cors_rule)
    set_storage_service_cors_properties(account_name, account_key, cors_rules)
    ```

1. Save your changes, activate your virtual environment and run the script:
    
    **Windows**
    ```
    python scripts\cors-enable.py
    ```

    **Linux**
    ```
    python scripts/cors-enable.py
    ```

### Installing CodaLab-CLI

1. Make sure you have the dependencies (Python 2.7 and virtualenv).  If you're running Ubuntu:

        sudo apt-get install python2.7 python2.7-dev python-virtualenv

2. Clone the CodaLab repository:

        git clone https://github.com/codalab/codalab-cli
        cd codalab-cli

3. Run the setup script (will install things into a Python virtual environment):

        ./setup.sh

4. Set your path to include CodaLab (add this line to your `.bashrc`):

        export PATH=$PATH:<path to codalab-cli>/codalab/bin

5. Optional: include some handy macros (add this line to your `.bashrc`):

        . <path to codalab-cli>/rc

Now you are ready to start using CodaLab!
