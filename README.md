# Pipeline_using_Jenkins_Shared_lib

In this project, we will  automate the build, versioning, containerization, and deployment of a Java Maven application to AWS using Kubernetes.

## Steps
- Create Elastic Container Registry (ECR) where our images will be hosted 
- Create credentials for ECR in Jenkins
= Adjust building and Tagging
- Install “gettext-base” tool on Jenkins
- Create secret for ECR so K8 can fetch the image
- Install kubectl inside Jenkins container
- Install aws-iam-authenticator tool inside Jenkins container
- Add AWS Credentials on Jenkins 
- Update Jenkinsfile
- Increment Version
= Build App
- Build and push to Docker Repo
= Deploy to K8 cluster
- Commit version update.

## Step 1: Create ECR

In your AWS console, create a private ECR and name it (e.g java-maven-app)

## Step 2 Create Credentials for ECR in Jenkins

- Upon creation of the registry, the ECR page has a cheatsheet/documentation that can be follow. 
- Retrieve an authentication token and authenticate your Docker client to your registry. Once your ECR credentials have been obtained, you can now create the credential in Jenkins.
- Navigate through Jenkins UI and create global credentials with the kind “username/password”. Give the credentials any name (e.g ecr-credentials), with the username 'AWS'. In the  "Password" box, paste the password of the registry which you generated.

## Step 3: Create secret for ECR  
This secret will hold the credentials and allow the image to be pulled into the kubernetes cluster. 

```
kubectl create secret docker-registry <secret-name> \
  --docker-server=<aws_account_id>.dkr.ecr.<region>.amazonaws.com \
  --docker-username=AWS \
  --docker-password=$(aws ecr get-login-password --region <region>) \
  --docker-email=<any-email> \
  --namespace=<namespace>

```
When created, the exact name of the secret is going to be referenced in the deployment manifest file in the ***spec*** block underneath ***imagePullSecrets***

## Write manifest files
In your local repo, create a folder called “Kubernetes” and create the following files in the folder: “deployment.yaml” and “service.yaml”. 

Deployment manifest: In the deployment container specification, we need to set an image because we are generating a new image each time the pipeline runs. The image name is dynamic and we need to set it through environmental variables. There are different ways to set env variables in a Jenkinsfile. One way is to set it as a script e.g via env.IMAGE_NAME=”$version-$BUILD_NUMBER”. Another way is to create an “environment”  inside the desired stage. 
Lastly, another way is by creating a global variable at the beginning of the pipeline after tools using an “environment” block.

 ## Install “gettext-base” tool on Jenkins: 

In the deploy stage, we need to execute “kubectl apply -f” but How do we get the jenkinsfile to read the ENV variables specified in the deployment.yaml? Our deployment file is just a template file, so before passing this script, we need to define the values that represent the placeholders of the deployment file. We can do this by using a command line tool called (environment substitute) envsubst.

## Background info on Envsubst

Envsubst  is a command-line utility that replaces environment variables in input text with their values. It's part of the gettext-base package on most Unix-like systems. Envsubst takes the file, looks for the syntax $ and the name of the variable. It then tries to match the name of the variable to any env variable defined in that context. The result of this search will then be piped on into the next command (kubectl apply). Envsubst will create a temporary file (a version of the file you passed) which contains the values that are substituted in place of the variable. 
We will repeat the same for Kubernetes/service.yaml as such ‘sh envsubst < Kubernetes/service.yaml | kubectl apply -f –‘

## How to install envsubst

enter your container as a root user

        ```
        docker exec -it -u 0 <containerid> /bin/bash

        ```
enter install command
            ```
         apt-get install gettext-base
    
         ```
this will install envsubst

## Install kubectl CL tool in Jenkins

This step must be done because we wil be executing kubectl commands in the pipeline

- Enter the jenkins container as a root user

```
docker exec -it -u 0 <containerid> /bin/bash
```
- Execute curl command (from the official source) to install kubectl binary, make it executable, and move it to a system-wide folder
```
curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl" && \
chmod +x ./kubectl && \
mv ./kubectl /usr/local/bin/kubectl
```
## Install aws-iam-authenticator binary for EKS
```
curl -o aws-iam-authenticator https://amazon-eks.s3.us-west-2.amazonaws.com/1.15.10/2020-02-22/bin/linux/amd64/aws-iam-authenticator
```
make it executable and move to PATH
```chmod +x aws-iam-authenticator
sudo mv aws-iam-authenticator /usr/local/bin/
```
## Create kubectl config file for jenkins (manually)
- the goal here is to create a kubeconfig file (in a remote server) and copy it to the jenkins container because the jenkins container is lightweight and has no editor
- create a config file called "config" and paste the contents of the aws kubeconfig documentation. 
- edit three attributes: cluster name, server endpoint, and certificate-authority-data, to the desired name and server endpoint (EKS API server endpoint).
- copy kubeconfig file into /var/jenkins_home in a .kube directory
- in jenkins home folder, create a directory called ".kube" 
- we can now copy the kubeconfig file from the remote server into the newly created .kube folder in the jenkins home directory 
```
docker cp config <containerid>>:/ var/jenkins_home/.kube
```
## Create AWS Credentials
- Navigate through Jenkins UI (pipeline)
- Create a credential with kind “Secret text” because we will create 2 credentials: one for access key and one secret key id. The key id is found in the ~/.aws on your local computer. 
- set the ID name Jenkins_aws_access_key_id
- Create another credential with Secret text for the secret access key and the access key is found in your local ~/.aws folder
- set the ID name Jenkins_aws_secret_access_key

##  Increment Version

In your pipeline, before the build stage, create a stage for increment version. This increment is going to cause a change in your git repository code (pom.xml). It needs to be checked back in to the repository so that the next time the pipeline runs, it starts with the changed version and not the old one

```
sh 'mvn build-helper:parse-version versions:set \
                        -DnewVersion=\\\${parsedVersion.majorVersion}.\\\${parsedVersion.minorVersion}.\\\${parsedVersion.nextIncrementalVersion} \
                        versions:commit'
def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
def version = matcher[0][1]
env.IMAGE_NAME = "$version-$BUILD_NUMBER"

```

## Build App Stage

 maven commands will be executed here. Inside the script block are the shell commands which will build our jar file

```
sh 'mvn clean package'

```

## Build docker image and push it to repo (“build image”): 

This stage contains our docker build, docker login, and docker push commands. In order to execute docker login, we need to access to credentials in  Docker Hub. The credentials ID to “ecr-credentials” to match the credentials you created you created

"withCredentials" will extract username and password from these credentials. 

## Define credentials and assign variables

The credentialsId should be exactly the name of the credentials in jenkins. 

``` withCredentials([usernamePassword(credentialsId: 'ecr-credentials', passwordVariable: 'PASS', usernameVariable: 'USER')])
```
## Execute your docker build commands and tag

The ECR URL has been dynamically set as an environmental variable (DOCKER_REPO_SERVER) in its own block outside. 

``` 
sh "docker build -t ${IMAGE_REPO}:${IMAGE_NAME} ."

```
## Docker log in

 The repository name has also been dynamically set a global variable in its own environment block.

```
sh "echo $PASS | docker login -u $USER --password-stdin ${DOCKER_REPO}

```
## Docker push: tag the full image name- this will build and push the image to the repository

```
sh "docker push ${IMAGE_REPO}:${IMAGE_NAME}"

```

## Deploy stage
- Set environmental variables for the AWS credentials (secret access key, access key id)
- the kubectl command will use the config file that was created (in the .kube/config folder)
- pass the deployment.yaml file into envsubst
- Envsubst takes on the file’s relative path. It will then take the file, look for the syntax $ and the name of the variable and try to match the name of the variable to any env variable defined in that context. The result of this search will then be piped on into the next command (kubectl apply). Envsubst will create a temporary file (a version of the file you passed) which contains the values that are substituted in place of the variable. 
- We will repeat the same for Kubernetes/service.yaml

## Commit verison update
- This will make  Jenkins commit the version increment to the git repository.
- We can do this by creating another stage after deploy called “commit version update” and in the script, we need credentials to the git repository.