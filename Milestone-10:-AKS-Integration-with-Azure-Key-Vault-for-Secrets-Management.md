1. Created an Azure key vault, and assigned myself with the key vault administrator role.
2. Created secrets within the key vault, These secrets are ```server-name```, ```server-username```, ```server-password```, and ```db-name```.
3. Enabled managed identity for AKS using the commands, ```az aks update --resource-group <resource-group> --name <aks-cluster-name> --enable-managed-identity``` and ```az aks show --resource-group <resource-group> --name <aks-cluster-name> --query identityProfile```.
4. Assigned permissions to the managed identity using the command ```az role assignment create --role "Key Vault Secrets Officer" \
  --assignee <managed-identity-client-id> \
  --scope /subscriptions/{subscription-id}/resourceGroups/{resource-group}/providers/Microsoft.KeyVault/vaults/{key-vault-name}```.
5. Updated ```app.py``` to integrate the azure identity and azure key vault libraries into the Python application code. 
6. Updated ```requirements.txt``` with updated dependency list.
7. Conducted end-to-end testing in AKS, began by conducting thorough testing of the modified application locally, ensuring seamless integration with Azure Key Vault. Then proceeded to deploy the modified application to the AKS cluster using the pre-established CI/CD pipeline. 