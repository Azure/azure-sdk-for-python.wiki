**This article should change before the actual 2.0.0 release.**

The 1.0.0 version contains a preview version of the ARM library. Since the 2.0.0 is based on a new code generator, there is a few modification to consider.
This article is ont for you if you use ASM legacy or ServiceBus management.

# Authentication
`azure.mgmt.common.SubscriptionCloudCredentials` is replaced by two classes:
* `msrestazure.azure_active_directory.UserPassCredentials`
* `msrestazure.azure_active_directory.ServicePrincipalCredentials`

# Class creation
For instance for the compute service, replace this:
```python
service = ComputeManagementClient(credentials)
```
by
```python
service = ComputeManagementClient(
    ComputeManagementClientConfiguration(
        credentials,
        subscription_id
    )
) 
```

# Async operation

Many async returns now a `msrestazure.azure_operation.AzureOperationPoller`. This class has a `wait` function which test for you the state of the operation and returns until it's finished. There is also a a `result` function which wait and return the instance object.
As a direct consequence, "status" and "provisioning_state" are no more available.

# Renaming

## Exceptions
`azure.common.AzureHttpError` -> `msrestazure.azure_exceptions.CloudError`

## Attribute of clients
`client.credentials.subscription_id` -> `client.config.subscription_id`
`client.long_running_operation_initial_timeout` -> `client.config.long_running_operation_timeout`

## Models

* Models are now in subpackage `models`. Enums are in a subpackage `models.enums`
* All the *Ip* part in a class name (e.g. IpAddress) are now uppercase (e.g. IPAddress)
* `OSDisk.virtual_hard_disk` -> `OSDisk.vhd`
* `GenericResourceExtended.name` -> `GenericResourceExtended.resource_type`
* When you create a deployment fron a template, the template has to be given as a dict object and not a string anymore


