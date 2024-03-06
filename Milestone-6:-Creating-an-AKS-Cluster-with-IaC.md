1. Defined the projects ```main.tf``` configuration file in main project repository ```aks-terraform```.
2. Defined provider block within the file, this enables Azure to call the service principal credentials.
3. Defined 2 input variables in new ```variables.tf``` file, being ```client_id``` and ```client_secret```. Then stored these as environment variables to store the values without exposing credentials.
4.  Integrated the networking module within the ```main.tf`` file.
5. Integrate the cluster module within the ```main.tf``` file.
6. Initialised the main project using ```terraform init``` then applied main project configuration by running ```terraform apply```.
7. Included ```terraform.tfstate``` and ```terraform.tfstate.backup``` in ```.gitignore``` to protect credentials.
8. Accessed the AKS cluster and saved the ```kubeconfig.yaml``` configuration within the project repository.
9. Pushed new IaC to github.
