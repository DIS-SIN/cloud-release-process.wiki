## Prerequisites

Install an EKS Cluster per [Deploying EKS](Deploying-EKS)

[Install kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

[Install docker](https://docs.docker.com/docker-for-mac/install/)

[Personal Docker Hub account](https://docs.docker.com/docker-id/)

In this example, we'll deploy the `open-registry` application that Sinan built.


## The Docker Build and Push Process

First, clone the repo

`git clone https://github.com/DIS-SIN/Open-Registry`

Build the container:

`docker build -t docker.io/yourid/openregistry .`

Login with your credentials:

`docker login`

Push the container to your personal Docker Hub repo:

`docker push docker.io/yourid/openregistry`

## The Kubernetes Deployment Process

Assuming you have installed an EKS cluster and have authenticated to it:

`kubectl run openregistry --image=docker.io/yourid/openregistry` --dry-run -o yaml > openregistry-deployment.yaml`

Now you have generated a Deployment and can apply it to your cluster:

`kubectl apply -f openregistry-deployment`

A few commands to check its status:

```kubectl get events
kubectl describe deployment openregistry-deployment
kubectl get pods
kubectl logs <podname> 
```

Assuming everything has deployed OK, you can now expose the service to the internet:

`kubectl expose deployment openregistry --type=LoadBalancer --name=openregistry --port=80 --target-port=5054 --dry-run -o > openregistry-service.yaml`

This command will generate a Service manifest that provisions an AWS Application Load Balancer listening on port 80. It'll direct requests to the backend pods on port 5054.

Apply it:

`kubectl apply -f openregistry-service.yaml`


The same commands from above can be used to troubleshoot the service.


