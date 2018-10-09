# Welcome to the jenkins wiki!

This page include all steps needed to get a CI/CD using jenkins and docker tools.

## Goal
- Run a dockerized Jenkins with basic tools and configurations to build an dockerized Angular/SpringBoot application using a GitHub SCM. 

## Assumptions
- Docker engine running in host.

## Steps
1. Run community CE image in priviliged mode and linking Docker configuration from host:

`docker run -p 7070:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock --privileged --name jenkins jenkins/jenkins:lts`

2. Give the right privileges and permissions for Docker usage to Jenkins:

* SU by default in order to avoid the sudo command (do that in host and container):

`sudo groupadd docker`
`sudo usermod -aG docker $USER`

* Change password to jenkins user:
- Star with root

`docker exec -u root -it jenkins bash`
`passwd jenkins`

* With jenkins user, to give the file access to docker.sock:

`ls -l /var/run/docker.sock`
`sudo chmod 666 /var/run/docker.sock`

3. Install useful tools for jenkins provided by linux docker container:
`apt-get update`
- Curl

`apt-get install curl`

NodeJS

`curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -`
`sudo apt-get install -y nodejs`
** Also use plugin in Global Tool Configurations
- Maven / Gradle


