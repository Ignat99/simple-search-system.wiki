Welcome to the simple-search-system wiki!

# K8S + ES

AWS admin for S3, EC2, Route53, IAM и VPC.

or for local 

https://kubernetes.io/docs/setup/minikube/

## [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/installing.html)

`pip install awscli --upgrade --user`

## [Kops](https://github.com/kubernetes/kops)

`wget -O kops https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64
chmod +x ./kops
sudo mv ./kops /usr/local/bin/`

## [kubectl](https://kubernetes.io/docs/reference/kubectl/overview/)

`wget -O kubectl https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl`

## [AWS console](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console)

* AmazonEC2FullAccess
* AmazonRoute53FullAccess
* AmazonS3FullAccess
* IAMFullAccess
* AmazonVPCFullAccess

Or manual

`aws iam attach-group-policy --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess --group-name kops
aws iam attach-group-policy --policy-arn arn:aws:iam::aws:policy/AmazonRoute53FullAccess --group-name kops
aws iam attach-group-policy --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess --group-name kops
aws iam attach-group-policy --policy-arn arn:aws:iam::aws:policy/IAMFullAccess --group-name kops
aws iam attach-group-policy --policy-arn arn:aws:iam::aws:policy/AmazonVPCFullAccess --group-name kops

aws iam create-user --user-name kops

aws iam add-user-to-group --user-name kops --group-name kops

aws iam create-access-key --user-name kops`

## SecretAccessKey and AccessKeyID in kops
`aws iam list-users`

`export AWS_ACCESS_KEY_ID=$(aws configure get aws_access_key_id)
export AWS_SECRET_ACCESS_KEY=$(aws configure get aws_secret_access_key)`

## DNS

For Kops 1.6.2 or new setings of DNS not needed, but need have name *.k8s.local

https://github.com/kubernetes/kops/blob/master/docs/aws.md#configure-dns

## S3 bucket

`aws s3api create-bucket \
   --bucket <your-unique-bucket-name> \
   --region us-east-1`

For different (from us-east-1) LocationConstraint

`aws s3api create-bucket \
   --bucket <your-unique-bucket-name> \
   --region us-west-1 \
   --create-bucket-configuration LocationConstraint=us-west-1`

`aws s3api put-bucket-versioning \
   --bucket <your-unique-bucket-name> \
   --versioning-configuration Status=Enabled`

## Cluster k8s

`export NAME=myfirstcluster.example.com
export KOPS_STATE_STORE=s3://your-bucket-name`

or without DNS setings

`export NAME=myfirstcluster.example..k8s.local
export KOPS_STATE_STORE=s3://your-bucket-name`


