1. Created ```variables.tf``` and added the needed input variables, as well as the outputs from the networking module previously defined.
2. Created ```main.tf``` and defined the needed cluster variables, which included the ```azurerm_kubernetes_cluster```, ``` default_node_pool```, and the ```service_principal```.
3. Created ```outputs.tf``` and defined 3 variables, ```aks_cluster_name```, ```aks_cluster_id```, and ```aks_kubeconfig```.
4. Initialised the cluster module using ```terraform init```.