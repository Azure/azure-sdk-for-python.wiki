This article is intended for MS employees that need to update a multi-api package.

There is currently 5 multi-api packages:
- azure-mgmt-compute
- azure-mgmt-resource
- azure-mgmt-storage
- azure-mgmt-network
- azure-mgmt-containerregistry

# How to regenerate the global Python client

These packages all have a global Python client that manages the api-version:

- azure.mgmt.compute.ComputeManagementClient
- azure.mgmt.storage.StorageManagementClient
- azure.mgmt.network.NetworkManagementClient
- azure.mgmt.containerregistry.ContainerRegistryManagementClient
- azure.mgmt.resource.
- azure.mgmt.resource.
- azure.mgmt.resource.
- azure.mgmt.resource.
- azure.mgmt.resource.

# What is if there is an update in an already packaged version?

- Generate the new code in the correct folder according to the API version
- Call `python .\scripts\multiapi_init_gen.py azure-mgmt-network`

  - This will print on **stdout** the last part of the the hub file (e.g. https://github.com/Azure/azure-sdk-for-python/blob/master/azure-mgmt-storage/azure/mgmt/storage/__init__.py). For now, you have to copy/paste manually this output into the file.

# What is if there is a new api-version?

- Copy on of the folder to the new name (i.e. copy v2017_06_01 to v2017_08_10).
- Generate the new code in the newly created folder
- Call `python .\scripts\multiapi_init_gen.py azure-mgmt-network`

  - This will print on **stdout** the last part of the the hub file (e.g. https://github.com/Azure/azure-sdk-for-python/blob/master/azure-mgmt-storage/azure/mgmt/storage/__init__.py). For now, you have to copy/paste manually this output into the file.

# How to change the default api-version loaded?

- Update the "models.py"  file (e.g. https://github.com/Azure/azure-sdk-for-python/blob/master/azure-mgmt-storage/azure/mgmt/storage/models.py)
- Update the "DEFAULT_API_VERSION" contstant (e.g. https://github.com/Azure/azure-sdk-for-python/blob/master/azure-mgmt-storage/azure/mgmt/storage/__init__.py)