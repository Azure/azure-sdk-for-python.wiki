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
- azure.mgmt.resource.FeatureClient
- azure.mgmt.resource.ManagementLockClient
- azure.mgmt.resource.PolicyClient
- azure.mgmt.resource.ResourceManagementClient
- azure.mgmt.resource.SubscriptionClient
- azure.mgmt.resource.ManagementLinkClient

There is a script that generates **the last part of the file**. Meaning you still have to get the stdout and put it manually in the file, to replace the last part of the file.

Respectively in order, the commands to generate the content:

- python .\scripts\multiapi_init_gen.py azure-mgmt-compute#compute
- python .\scripts\multiapi_init_gen.py azure-mgmt-storage
- python .\scripts\multiapi_init_gen.py azure-mgmt-network
- python .\scripts\multiapi_init_gen.py azure-mgmt-containerregistry
- python .\scripts\multiapi_init_gen.py azure-mgmt-resource#features
- python .\scripts\multiapi_init_gen.py azure-mgmt-resource#locks
- python .\scripts\multiapi_init_gen.py azure-mgmt-resource#policy
- python .\scripts\multiapi_init_gen.py azure-mgmt-resource#resources
- python .\scripts\multiapi_init_gen.py azure-mgmt-resource#subscriptions
- python .\scripts\multiapi_init_gen.py azure-mgmt-resource#links

# What is if there is an update in an already packaged version?

- Generate the new code in the correct folder according to the API version ([here](https://github.com/Azure/azure-sdk-for-python/wiki/Generate-a-Python-SDK-from-a-Swagger-file))
- regenerate the global Python client

# What is if there is a new api-version?

- Copy on of the folder to the new name (i.e. copy v2017_06_01 to v2017_08_10).
- Generate the new code in the newly created folder ([here](https://github.com/Azure/azure-sdk-for-python/wiki/Generate-a-Python-SDK-from-a-Swagger-file))
- regenerate the global Python client

# How to change the default api-version loaded?

- Update the "models.py"  file (e.g. https://github.com/Azure/azure-sdk-for-python/blob/master/azure-mgmt-storage/azure/mgmt/storage/models.py)
- Update the "DEFAULT_API_VERSION" contstant (e.g. https://github.com/Azure/azure-sdk-for-python/blob/master/azure-mgmt-storage/azure/mgmt/storage/__init__.py)