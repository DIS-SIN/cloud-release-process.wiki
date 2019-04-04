Welcome to the cloud-release-process wiki!

# TODO

## What does it take to build & deploy today?

* Create Azure container service
* Configure Azure container service (ssl etc.)
* Manually build docker container
* Manually Pull from Azure container service
* Manually set up VM
* Manually configure web server (NGINX ect)
* Manually clone code from github
* Manually daemonize processes 
* Manually set up databases
* Manually set up SSH access to server (lose keys a lot of the time)
* Manually testing apps to ensure they work 
* Manually updating apps and Deamons by pulling latest code from github on the server 
* Must be super admin to be able to easily deploy resources


More details welcome.

## What do we want our end state to look like?  

### Priority
* Choose a deployment target - CDS, Stats Can, ESDC etc. have chosen managed Kubernetes services on either Azure.
* 1-click deploy
* 1-click rollback
* Everything versioned
* No manual steps
* Developers have access to deploy whatever they want when they want
* Real costing reports per project to ensure resource efficiency 

# Wishlist

* Security scanning
* Centralized logging
* Centralized monitoring
* Centralized authentication



*** 
Potential Tools


* Weave Cloud (Supported Product) - CD/Monitoring/Logging
* Weave Flux (OSS) - CD 
* Azure DevOps - CI/CD
* AWS CodeDeploy - CI/CD
* GitLab Auto DevOps - CI/CD
* CircleCI - CI

