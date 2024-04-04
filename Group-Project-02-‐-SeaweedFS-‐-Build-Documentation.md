# Navigation

* Main Project
    * Overview
    * Objectives
    * Completing the project
        * Part 01 -
        * Part 02 -
        * Part 03 -
        * Part 04 -
        * Part XX - Deliverables
* Further Research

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






