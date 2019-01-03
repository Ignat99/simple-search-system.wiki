Welcome to the simple-search-system wiki!

# K8S + ES

AWS admin for S3, EC2, Route53, IAM и VPC.

or for local 

https://kubernetes.io/docs/setup/minikube/

[AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/installing.html)

`pip install awscli --upgrade --user`

[Kops](https://github.com/kubernetes/kops)

`wget -O kops https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64
chmod +x ./kops
sudo mv ./kops /usr/local/bin/`

[kubectl](https://kubernetes.io/docs/reference/kubectl/overview/)

`wget -O kubectl https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl`
