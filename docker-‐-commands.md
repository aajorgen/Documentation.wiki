

# Uninstall old Docker versions
	sudo apt-get remove docker docker-engine docker.io containerd runc


# Update the apt package index and install packages to allow apt to use a repository over HTTPS
  sudo apt-get update

  sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-com


# Add Docker’s official GPG key
	curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -


# Repair apt-add repository
	sudo add-apt-repository ppa:rafaeldtinoco/lp1871129
	sudo apt update
	sudo apt install libc6=2.31-0ubuntu8+lp1871129~1 libc6-dev=2.31-0ubuntu8+lp1871129~1 libc-dev-bin=2.31-0ubuntu8+lp1871129~1 -y --allow-downgrades
	sudo apt-mark hold libc6


# Check docker repository fingerprint
	sudo apt-key fingerprint 0EBFCD88



# Set up stable repository
  sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"


# Install Docker CE
	sudo apt-get update
	sudo apt-get install docker-ce docker-ce-cli containerd.io


# List the versions available in your repo
	apt-cache madison docker-ce


Get the version string from the wanted Docker version

# Install a specific version
	Ex. <sudo apt-get install docker-ce=<VERSION_STRING> docker-ce-cli=<VERSION_STRING> containerd.io>

	sudo apt-get install docker-ce=5:19.03.12~3-0~ubuntu-focal docker-ce-cli=5:19.03.12~3-0~ubuntu-focal containerd.io


sudo docker run -d -p 9000:9000/tcp cd645f5a4769 -v "/var/run/docker.sock:/var/run/docker.sock"
