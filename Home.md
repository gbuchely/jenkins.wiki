# Welcome to the jenkins wiki!

This page include all steps needed to get a CI/CD using jenkins and docker tools.

## Goal
- Run a dockerized Jenkins with basic tools and configurations to build an dockerized Angular/SpringBoot application using a GitHub SCM. 

## Assumptions
- Docker engine running in host.

## Steps
1. Run community CE image in priviliged mode and linking Docker configuration from host:

`docker run -p 7070:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock --privileged --name jenkins jenkins/jenkins:lts
`
2. 

## WORKING ...
* SU by default for to avoid the sudo command (Do that in host and container)

sudo groupadd docker
sudo usermod -aG docker $USER





