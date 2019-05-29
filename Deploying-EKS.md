
Prerequisites: An AWS account.


Install the `eksctl` tool

https://eksctl.io/

Run the following command to provision a cluster named `dis-sin-kube` in `us-east-2` with a default of 2x `m5.large` nodes, a dedicated VPC, and the standard EKS AMI.
 
`eksctl create cluster --name dis-sin-kube --region us-east-2 --tags Environment=Staging`

OR

`eksctl create cluster -f config.yaml`


A sample `config.yaml` is in this repo.

Update your kubeconfig

`eksctl utils write-kubeconfig --namne dis-sin-kube --region us-east-2`

Accessing our current cluster

`eksctl utils write-kubeconfig --name dis-sin-staging --region us-east-2`

Run `kubeconfig get pods` to confirm you can access it.


# Note 

When using `external-dns`, you must add the IAM policy `external-dns` to the new EKS clusters' nodegroup role

# TODO

Document steps in creating `ingressController-iam-policy` & adding nodegroups to it.