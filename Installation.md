This file provides installation information for

- Installation of Docker on a virtual machine or other Ubuntu server
- Installation of nbgraderutils



# Docker installation on Ubuntu 16.04 virtual machine

### Upgrade to Ubuntu 18.04 LTS

    sudo apt-get update
    sudo apt-get upgrade --yes
    sudo apt-get dist-upgrade --yes
    sudo do-release-upgrade

Source: http://www.ubuntubuzz.com/2018/04/how-to-upgrade-ubuntu-from-1604-lts-to-1804-lts-using-command-lines.html


### Docker installation

    sudo apt-get update
    sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common
 
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo apt-key fingerprint 0EBFCD88
 
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
 
    sudo apt-get update
    sudo apt-get install docker-ce
    sudo docker run hello-world

Source: https://docs.docker.com/install/linux/docker-ce/ubuntu/#os-requirements



# Installation of nbgraderutils

    # Get the dockerfile and executable shell scripts
    wget https://github.com/dice-group/nbgraderutils/raw/master/docker/1-build-image.sh
    wget https://github.com/dice-group/nbgraderutils/raw/master/docker/2-run-container.sh
    wget https://github.com/dice-group/nbgraderutils/raw/master/docker/Dockerfile
    wget https://github.com/dice-group/nbgraderutils/raw/master/scripts/bash.sh
    chmod +x *.sh
    
    # Optional: Edit the files to set IDs, ports, directories, etc.
    # Especially check, if the mount point in 2-run-container.sh is correct:
    # MOUNT_DIR_HOST="/mnt/nbgjava"
   
    # Create the docker image
    sudo ./1-build-image.sh 
    
    # Create the docker container
    sudo ./2-run-container.sh 
    
    # Change the passwords for the two existing users
    sudo ./bash.sh
    usermod --password $(openssl passwd -1 <PSW>) nbgadmin
    usermod --password $(openssl passwd -1 <PSW>) nbguser

You should be able to login and create notebooks via your browser.  
The URL depends on your configuration settings, e.g. [https://localhost/](https://localhost/).


### Final additions

* [[Debug]] Information to handle errors
* [[CreateStudents]] Scripts to generate student accounts
* [[HTTPS]] Create certificates using letsencrypt
* [[Backup]] Using SSH/rsync to create backups