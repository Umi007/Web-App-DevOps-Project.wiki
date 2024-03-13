1. Created an Azure DevOps project, ```DevOps Pipeline Project``` and initiated the Azure DevOps CI/CD Pipeline setup.
2. Established an Azure DevOps DockerHub Service Connection, ```DockerHub Connection```.
3. Confiured the Pipeline for Docker Image Build and Push using the ```buildandPush``` command. Also created a trigger so that the pipeline automatically runs whenever there is A push to the ```main``` branch of the repository.
4. Established an Azure DevOps AKS Service Connection, ```AKS Connection``` of type ```Azure Resource Manager```.
5. Configured the pipeline to incorporate the ```Deploy to Kubernetes``` task.
6. Tested and validated the Pipeline, to do so I first monitored the pods on my local machine, then initiated port forwarding, lastly I accessed the application locally to ensure everything was running smoothly.