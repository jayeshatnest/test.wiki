Docker Installation on Windows 7
============================

INSTALL CHOCOLATEY (If not already done)
- install chocolatey package manager by following instructons on https://www.chocolatey.org/install

INSTALL VIRTUALBOX (If not already done)
- Run below command from command prompt
	choco install -y virtualbox

INSTALL DOCKER
- Run below command from command prompt
	choco install -y docker

INSTALL DOCKER MACHINE
- Run below command from command prompt
	choco install -y docker-machine

INSTALL DOCKER TOOLBOX
- Run below command from command prompt
	choco install docker-toolbox 
- It will prompt to run script for installing "git" and "toolbox"; specify "Y" and press Enter key.

SETUP DOCKER DIRECTORY
- By default docker directory is under user home directory as .docker e.g. C:\Users\Jayesh\.docker
- Create directory on drive where more space available e.g. D:\docker
	mkdir D:\docker\
- Create juction to this directory for default docker location
	cmd /c mklink /J C:\Users\Jayesh\.docker D:\docker

CREATE DOCKER MACHINE
- Run below command to create docker machine
	docker-machine --native-ssh create -d virtualbox default
- This wll take sometime as it will download boot2docker image for creating docker machine

DAILY WORK

To recap how to use this Docker Machine you normally do the following steps after booting your notebook.

docker-machine start
docker-machine env | iex

Then you can work with this default Linux Docker VM.

- Start a powershell and run below command to start a shell to docker machine default
	docker-machine env --shell powershell default | iex
- Now you can use docker commads for creating new registry, pull, push, tags, etc.

DELETE A DOCKER MACHINE
- Run below command
	docker-machine rm -f default
- Where default is the name of docker machine to be deleted

References
=========
https://stefanscherer.github.io/yes-you-can-docker-on-windows-7/
https://docs.docker.com/machine/drivers/virtualbox/
https://stefanscherer.github.io/get-started-with-docker-on-windows-using-chocolatey/