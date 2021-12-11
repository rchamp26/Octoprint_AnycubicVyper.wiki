I used MJPG streamer in a docker to keep it contained from Octoprint and the host machine itself. It's also very easy to update it should I even need to. 

# Update the device
`sudo apt update`
`sudo apt upgrade`
# install pre-reqs
```
sudo apt install \
apt-transport-https \ 
ca-certificates \ 
curl \ 
gnupg2 \ 
software-properties-common
```

After this is installed, reboot your device
`sudo reboot`

# Install Docker
From your home directory, create a directory and change to it
`mkdir docker`
`cd docker`
```
Run the official [docker install script](https://github.com/docker/docker-install)
`curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh`

Check to see if a user group "docker" has been created. if so add your user to the docker group, so you don't have to run commands as sudo.
`sudo usermod -aG docker [yourusername]`
log out and lock back in for changes to take effect
 
Once logged back in, check to see if Docker is up and running
`docker ps`

Install docker-compose
`sudo apt install docker-compose`
