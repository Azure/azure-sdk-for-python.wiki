This doc clarify some common misunderstandings about Python SDK.

# How to update an existing resource with `create_or_update/begin_create_or_update`

An operation named `create_or_update/begin_create_or_update` of Python SDK usually matches `PUT`. To update a filed of existing resource, users must do like:
```python
    ...
    # get all fileds of existing resource
    agent_pool = client.agent_pools.get(
        resource_group_name="rg1",
        resource_name="clustername1",
        agent_pool_name="agentpool1",
    )
 
    agent_pool.max_count = 10
    agent_pool.min_count = 1
    # change any filed that you want
    #...
 
    response = client.agent_pools.begin_create_or_update(
        resource_group_name="rg1",
        resource_name="clustername1",
        agent_pool_name="agentpool1",
        parameters=agent_pool,
    ).result()
```

Users may have confusion: **why can't I set the filed directly but have to get the existing resource filed?** Here is [guideline about PUT](https://www.geeksforgeeks.org/difference-between-put-and-patch-request/):
![image](https://github.com/Azure/azure-sdk-for-python/assets/70930885/a19c6ce3-53bf-472c-a255-cb5e17c00e67)

So the question becomes: **Why does `PUT` has such strange limitations when update existing resource?** To explain the question, let us assume special scenarios:

- User A want to delete a field X, so A set the filed X with None and think: **Now that I set X with None, service shall delete X**
- User B want to update a field Y, so B only set the filed Y and think: **Now that I don't set X and it shall be None, service shall keep X same as before**

Why is there such ambiguity? **It is caused by the meaning of `None`**(in other language, it may be named `null`/`undefined`/...). `None` has two kinds of different meaning in nature: **delete it or keep it same as before**. To eliminate the ambiguity, `PUT` adopts meaning that `delete it` so if users want to update existing resource, they have to get all the filed of the resource and update specific feild.

# Different ways to set body parameter of an operation 
Usually, operation has a body parameter corresponding to http request body. For Python SDK users, there are 2 ways to set the body parameter.
```python
from azure.identity import DefaultAzureCredential
from azure.mgmt.network import NetworkManagementClient

client = NetworkManagementClient(credential=DefaultAzureCredential(), subscription_id="subid")

# 1: with json-like object
response = client.public_ip_addresses.begin_create_or_update(
    resource_group_name="rg1",
    public_ip_address_name="test-ip",
    parameters={"location": "eastus", "properties": {"dnsSettings": {"domainNameLabel": "dnslbl"}}},
).result()
print(response.as_dict())

# 2: With native model
from azure.mgmt.network.models import PublicIPAddress, PublicIPAddressDnsSettings
parameters = PublicIPAddress(location="eastus", dns_settings=PublicIPAddressDnsSettings(domain_name_label="dnslbl"))
response = client.public_ip_addresses.begin_create_or_update(
    resource_group_name="rg1",
    public_ip_address_name="test-ip",
    parameters=parameters,
).result()
print(response.as_dict())
```

In model, the signature name is snake-case like `domain_name_label`; in json-like object, the name is camel-case like `domainNameLabel`

# Debug guide
This guide is to help Python SDK users to get the process about how SDK call REST api.

(1) Copy the following code in your `.py` file

```python
import sys
import logging

logging.basicConfig(level=logging.DEBUG,
                    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
                    stream=sys.stdout)
```
(2) set `logging_enable=True` when calling operation:
```python
client.operation_group.operation(..., logging_enable=True)
```
(3) Run your `.py` you could find the log info in screen. It is convenient to get the process about how SDK call REST api:

![image](https://github.com/Azure/azure-sdk-for-python/assets/70930885/d88fd936-e46f-45a2-a180-1eed4712c41a)

# Build private package with PR

This part will show how to build private package(e.g. `azure-mgmt-devcenter`) locally with a [PR](https://github.com/Azure/azure-sdk-for-python/pull/35049):

1. Install dependencies
```
PS D:\dev\azure-sdk-for-python> pip install wheel setuptools build
```

2. pull the target branch
![image](https://github.com/Azure/azure-sdk-for-python/assets/70930885/a0762b7e-1b80-4a1c-958a-44c53b610928)
Github shows the branch with `azure-sdk:t2-devcenter-2024-04-03-14415`, which contains remote repo name `azure-sdk` and branch name `t2-devcenter-2024-04-03-14415`
```
PS D:\dev\azure-sdk-for-python> git remote add azure-sdk https://github.com/azure-sdk/azure-sdk-for-python.git
PS D:\dev\azure-sdk-for-python> git fetch azure-sdk t2-devcenter-2024-04-03-14415
PS D:\dev\azure-sdk-for-python> git checkout t2-devcenter-2024-04-03-14415
```

3. Step into target package folder where `setup.py` or `pyproject.toml` is then run:

```
PS D:\dev\azure-sdk-for-python\sdk\devcenter\azure-mgmt-devcenter> python -m build
```

Then you can get the private package at `dist` folder:

<img width="566" height="202" alt="image" src="https://github.com/user-attachments/assets/66dd017c-38a6-4c30-9019-54c159034376" />

# Duplicated Models
TypeSpec permits defining models with the same name in different namespaces:

```typespec
namespace Service;

model Foo {
  prop: string;
}

namespace SubService {
  model Foo {
    name: string;
  }
}
```

During Python SDK generation, all models surface in a single Python package namespace. Identical model names collide, so one must be renamed.

To resolve this, apply the `@clientName` decorator in `client.tsp` to give a distinct Python name:

```python
# In client.tsp add:
# @@clientName(Service.SubService.Foo, "SubFoo", "python");

# Generated Python code (models/_models.py):
class Foo:
    ...  # from Service.Foo

class SubFoo:
    ...  # renamed from Service.SubService.Foo

# Usage
from service.models import Foo, SubFoo

foo = Foo(prop="hello")
subfoo = SubFoo(name="world")
```

# Download private package from PR of `Azure/azure-rest-api-specs` repo

If you want to get a private package from PR of `/Azure/azure-rest-api-specs` repo, you could download it directly from CI by following steps:

- Step 1

<img width="1382" height="1095" alt="image" src="https://github.com/user-attachments/assets/d1b6ccea-7071-45cc-82fd-7f71f19fc8d9" />

- Step 2

<img width="2011" height="517" alt="image" src="https://github.com/user-attachments/assets/8edbd2fd-64df-46af-91eb-a3dd1cf3d188" />

- Step 3

<img width="1977" height="729" alt="image" src="https://github.com/user-attachments/assets/a439d0ac-95a1-4bf5-b62a-f7503ed56f2b" />

- Step 4

<img width="2001" height="624" alt="image" src="https://github.com/user-attachments/assets/6f7ab060-e14b-4d78-8359-d908c0183e07" />


# Renaming Parameters Nested in Anonymous Models

**Scenario**

The scenario involves renaming an input parameter in the generated Python SDK using `@@clientName` when the parameter is defined in an anonymous model used as the parameter type of an operation. TypeSpec currently does not allow direct references to such parameters because the anonymous model is not directly exposed.

In the original attempt, the operation was defined as:

```tsp
interface Agents {
  @post
  @route("/agents/{agent_name}")
  @tag("Agents")
  updateAgent is AgentOperation<
    {
      @path
      @clientName("name", "python")
      agent_name: string;

      ...UpdateAgentRequest;
    },
    AgentObject
  >;
}
```

and in `client.tsp`:

```tsp
@@clientName(Agents.updateAgent::parameters.agent_name, "name", "python");
```

When compiling, TypeSpec reports the following error:

```text
Model doesn't have member agent_name
```

This shows that the parameter defined in the anonymous model used as a template argument to `AgentOperation` is not directly addressable via `@@clientName`.

**Resolution**

To make the parameter accessible for renaming, the anonymous model is first factored out into a named alias. The pattern can be illustrated with the following simplified TypeSpec definitions:

```tsp
alias UpdateAgentParams = {
	@path agent_name: string;
};

interface MyOp {
  @post
  @route("/agents/{agent_name}")
  @tag("Agents")
  updateAgent1 is AgentOperation<
    {
      UpdateAgentParams: UpdateAgentParams;

      ...UpdateAgentRequest;
    },
    AgentObject
  >;
}
```

and in `client.tsp`:

```tsp
@@clientName(UpdateAgentParams.agent_name, "name", "python")
```