**# Welcome to the AWS-EKS-Kubernetes wiki!**

**## 01-EKS-Create-Cluster-using-eksctl**

### Install AWS, kubectl & eksctl CLI's

Step - 1: Install AWS CLI and configure AWS CLI in the local system

Download Binary: https://awscli.amazonaws.com/AWSCLIV2.msi
Install the downloaded binary (standard windows install)
Check the version:
`aws --version`
`aws-cli/2.0.8 Python/3.7.5 Windows/10 botocore/2.0.0dev12`

Step - 2: Install kubectl CLI

**Install kubectl**
`mkdir kubectlbinary`
`cd kubectlbinary`
`curl -o kubectl.exe https://amazon-eks.s3.us-west-2.amazonaws.com/1.16.8/2020-04-16/bin/windows/amd64/kubectl.exe`

**Update the system Path environment variable**
`C:\Users\*****\Documents\kubectlbinary`

**Verify the kubectl client version**
`kubectl version --short --client`
`kubectl version --client`

Step - 3: Install eksctl CLI

Reference: https://docs.aws.amazon.com/eks/latest/userguide/getting-started-eksctl.html