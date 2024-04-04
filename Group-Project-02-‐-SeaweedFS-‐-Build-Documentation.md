# Navigation

* [Build Documentation](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation#build-documentation)
    * [Part 01 - Installing and Configuring SeaweedFS on DOCKER01 & CONTROLLER](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation#part-01---installing-and-configuring-seaweedfs-on-docker01--controller)
    * [Part 02 - Setting up Seaweed Master Server on DOCKER01](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation#part-02---setting-up-seaweed-master-server-on-docker01)
    * [Part 03 - Setting up SeaweedFS volume server on DOCKER01 & CONTROLLER](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation#part-03---setting-up-seaweedfs-volume-server-on-docker01--controller)
    * [Part 04 - Installing and setting up Apache on CONTROLLER](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation#part-04---installing-and-setting-up-apache-on-controller)
* [Test Script](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation#test-script)
    * [Part 01 - Uploading a file to a volume server](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation#part-01---uploading-a-file-to-a-volume-server)
    * [Part 02 - Accessing the file through MGMT01](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation#part-02---accessing-the-file-through-mgmt01)
    * [Part 03 - Removing a file from the file server](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation#part-03---removing-a-file-from-the-file-server)
    * [Part 04 - Creating a file with a TTL](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation#part-04---creating-a-file-with-a-ttl)
    * [Part 05 - Acquiring a webpage from Apache](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation#part-05---acquiring-a-webpage-from-apache)

# Build Documentation
### Part 01 - Installing and Configuring SeaweedFS on DOCKER01 & CONTROLLER

On DOCKER01, run the following command to update all installed packages as to avoid issues when completing build installation:

    sudo apt update
    # Note: might need to update keys because of the old vm. A simple workaround is as follows:
    sudo cp /etc/apt/trusted.gpg /etc/apt/trusted.gpg.d/

After updating, run the following command to install dependencies and tools that will be used within this project:

    # Install dependencies and tools.
    sudo apt install firewalld curl wget zip git build-essential autoconf automake gdb git libffi-dev zlib1g-dev libssl-dev golang firewalld -y
    
    # Install Go which is required to assemble the build.
    sudo snap install go --classic

After finishing installing the prerequisites, clone and make the build with the following commands:

    # Navigate to the home directory
    cd ~
    # Clone the Git repository
    git clone https://github.com/chrislusf/seaweedfs.git
    # Go into the newly cloned repository
    cd ~/seaweedfs
    # Make the build
    make install

Alternatively you can use the tarball below:

    # Retrieve the tarball file
    wget https://github.com/seaweedfs/seaweedfs/releases/download/3.64/linux_amd64.tar.gz
    # Extract the tarball
    tar -xvzf linux_amd64.tar.gz

With the build made, copy it into the default installation directory, and check the SeaweedFS’ version in order to ensure it has been installed properly:

    # Copy the application to the default installation directory
    sudo cp ~/go/bin/weed /usr/local/bin/
    # Check SeaweedFS version to indicate a successful installation
    weed version

### Part 02 - Setting up Seaweed Master Server on DOCKER01

With the build assembled and installed, it is time to start setting up the master server. On DOCKER01 run the following command to create a new configuration file:

    # Create a new seaweed systemd service configuration file for the master server
    sudo vi /etc/systemd/system/seaweedmaster.service

Fill in the following content, or download the configuration file at this link here.

    [Unit]
    Description=SeaweedFS Master
    After=network.target
    
    [Service]
    Type=simple
    User=root
    Group=root
    
    ExecStart=/usr/local/bin/weed master
    WorkingDirectory=/usr/local/bin/
    SyslogIdentifier=seaweedfs-master
    
    [Install]
    WantedBy=multi-user.target

Reload the systemd manager configuration, and start and enable seaweedmaster:

    # Reload the systemd manager configuration
    sudo systemctl daemon-reload
    
    # Start and enable seaweedmaster
    sudo systemctl start seaweedmaster
    sudo systemctl enable seaweedmaster

Check the status of seaweedmaster.service to ensure that it is up and running:

    # Check the status of seaweedmaster.service to ensure it is up and running
    sudo systemctl status seaweedmaster.service

### Part 03 - Setting up SeaweedFS volume server on DOCKER01 & CONTROLLER

On both DOCKER01 & CONTROLLER, create a share for setting up volume servers:

    # Navigate to the home directory
    cd ~
    
    # Create a new directory with the name “seaweedshare”
    mkdir seaweedshare

On both DOCKER01 & CONTROLLER, run the following command to create a new service configuration file for the volume servers:

    # Create a new seaweed systemd service configuration file for the volume server
    sudo vi /etc/systemd/system/seaweedvolume1.service

Fill in the following content, or download the configuration file at this link here.

    [Unit]
    Description=SeaweedFS Volume
    After=network.target
    
    [Service]
    Type=simple
    User=root
    Group=root
    
    ExecStart=/usr/local/bin/weed volume -dir="/home/isaiah-adm/seaweedshare" -max=10 -mserver="10.0.5.12:9333" -port=8081 -dataCenter=DOCKER01 -rack=rack1
    WorkingDirectory=/usr/local/bin/
    SyslogIdentifier=seaweedfs-volume
    
    [Install]
    WantedBy=multi-user.target

### Part 04 - Installing and setting up Apache on CONTROLLER

With SeaweedFS configured, move onto installing a service such as Apache to use it:

    # Install apache2 on CONTROLLER
    sudo apt install apache2

Configure /var/www/html/index.html to acquire the image hosted by SeaweedFS, a sample file can be viewed at this link here:

    <html>
        <head>
            <title>Team IMP</title>
        </head>
        <body style="margin: 0px;">
            <div style="width: 100%; height: 200px; background-color: #19085b; display:inline-block; margin:  0px; outline: none;">
                <h1 style="font-family: Georgia; font-size: 50px; color:white; text-align: center;">Team IMP</h1>
                <p style="font-family: Georgia; font-size: 20px; color:white; text-align: center;">Isaiah River, Morgan Connors, Peyton Pajak-Leavy</p>
            </div>
            <h1 style="font-family: Georgia; font-size: 50px; color:#19085b; margin-left:5%; margin-top: 5%; text-align: left;">Hosted Files:</h1>
            <div style="margin-left: 5%; margin-right: 5%; margin-bottom: 10%; float: center; width: inherit; height: 400px; background-color: #ddd" >
		<embed src="http://docker01-isaiah:8081/FID"
           </div>
        </body>
    </html>

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/7479dfc0-1048-4630-8e65-1f0d7e6fa640)


Open up CONTROLLER’s firewall (Note: used port 100 because 80 is occupied, can use whatever port you want):

    # Open up port 100/tcp permanently
    sudo firewall-cmd --add-port=100/tcp --permanent
    # Reload the firewall
    sudo firewall-cmd --reload

***

# Test Script

### Part 01 - Uploading a file to a volume server

First test uploading a file to the volume server: 

    # Retrieve FID with the curl command from the master server
    curl http://DOCKER01:9333/dir/assign
    
    # Upload the file making use of the FID, and address 
    curl -F file=@FileName http://DOCKER01:8081/FID

### Part 02 - Accessing the file through MGMT01

After uploading the file, try accessing the file through a web browser on MGMT01:

    # Launch a browser and connect to the file using the following format:
    http://DOCKER01/FID
    
    # Determine if the file has been replicated by checking CONTROLLER’s address
    http://CONTROLLER/FID

### Part 03 - Removing a file from the file server

Next attempt to delete the file using the following command:

    curl -X DELETE http://DOCKER01/FID
    
Reload a web page to ensure that it has been removed:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/6e5e6cd6-ca2f-4361-b0be-20a5c8632ff1)

### Part 04 - Creating a file with a TTL

    # Upload a file with a time to live. 
    
    curl -F file=@/FileName http://DOCKER01/FID?ttl=Xm
    
    # Verify the file is accessible before it expires
    http://DOCKER01/FID

Reload after the TTL has expired:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/f5111cec-aa80-4cce-9f35-927c28121583)

### Part 05 - Acquiring a webpage from Apache

Finally make use of your service to access the file’s hosted via SeaweedFS. In this case, open your favorite browser or curl and visit the Apache server on CONTROLLER: 

    # Navigate to the Apache Server showcasing the file hosted by SeaweedFS
    http://CONTROLLER:100

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/8c59b485-b716-4013-b98d-137466d967dd)

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>
