This repository demonstrates the following:

* How to implement a multi-branch pipeline using Jenkins
* How to detect the branch being built and spin up a "Side car" container for that branch are ensure that the host port the container maps to is not already in use
*** The use of a build slave for spinning containers up on **

The build pipeline in the Jenkins file carries out the following:

Checks a SSDT project out of GitHub
Creates a DACPAC using msbuild from the SSDT project
Spins up a docker container using Microsofts Linux image (microsoft/mssql-server-linux:2017-GA) on the build slave using the name of branch as part of the contain name in order to ensure that it is unique, it also uses the branch name in order to map port 1433 to a unique port on the host.
Deploys the DACPAC to the container on the build slave
Removes the container
A blog post to accompany this repo can be found at:

https://chrisadkin.io/2017/09/08/jenkins-hybrid-windows-linux-build-pipelines-for-docker-and-sql-server/