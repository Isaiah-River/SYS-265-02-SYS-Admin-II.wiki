## Part 00 - Prerequisites 

### Ensure DOCKER01-isaiah is connected to the isaiah.local domain

Launch PUTTY on MGMT01-isaiah, and start a remote session into DOCKER01-isaiah:

Ping MGMT01-isaiah to ensure that DOCKER01-isaiah is able to resolve by name:

    ping mgmt01-isaiah

### Test ownCloud connectivity:

Ensure that isaiah-adm has Docker permissions:

    sudo usermod -aG docker isaiah-adm

Run a temporary owncloud Docker server for testing purposes:

    docker run --rm --name oc-eval -d -p8080:8080 owncloud/server

Navigate out of the remote session and open a web browser. Navigate to:

    http://docker01-isaiah:8080

If all is well, you should be presented with a ownCloud page stating you cannot access as your domain is not allowed access. Navigate back to the remote session into DOCKER01-isaiah. Remove this temporary ownCloud instance with:

    docker kill oc-eval


    
## Part 01 - Test ownCloud connectivity
## Part 02 - Building a customized ownCloud Docker image
## Part 03 - Configuring and connecting to ownCloud
