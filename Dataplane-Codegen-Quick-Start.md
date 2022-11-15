Getting Started - Generate SDK With Dataplane Codegen and Cadl
================================================================

Note: if you’re still generating SDK from Swagger with DPG, please read [Dataplane Codegen Quick Start For Swagger](https://github.com/Azure/azure-sdk-for-python/wiki/Dataplane-Codegen-Quick-Start-For-Swagger)

# Support

For more questions and general overview of the process, please refer to https://aka.ms/azsdk/dpcodegen 

# Prerequisites

- [Python 3.7](https://www.python.org/downloads/windows/) or later is required

- [Node.js 16 LTS](https://nodejs.org/en/download/) or later is required

## Setup your repo

- Fork and clone the [azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) repo (we call it's name `SDK repo` and it's absolute path **{SDK_REPO_ROOT}**)

- Create a branch in SDK repo to work in

- Fork and clone the [azure-rest-api-specs](https://github.com/Azure/azure-rest-api-specs) repo in the same folder with `SDK repo`(we call it `Rest repo`)

## Project service name and package name

Two key pieces of information for your project are the `service_name` and `package_name`.

The `service_name` is the short name for the Azure service. The `service_name` should match across all the SDK language repos
and should be name of the directory in the specification folder of the azure-rest-api-specs repo that contains the REST API definition file.
An example is Service Bus, whose API definitions are in the `specifications/servicebus` folder of the azure-rest-api-specs repo,
and uses the `service_name` "servicebus".
Not every service follows this convention, but it should be the standard unless there are strong reasons to deviate.

In Python, a project's `package name` is the name used to publish the package in [PyPI](https://pypi.org/).
For data plane libraries (management plane uses a different convention), the `package_name` could be just `azure-{service_name}`.
An example is "azure-servicebus".

Some services may need several different packages. For these cases a third component, the `module_name`, is added to the `package_name`,
as `azure-{service_name}-{module_name}`.
The `module_name` usually comes from the name of the REST API file itself or one of the directories toward the end of the file path.
An example is the Synapse service, with packages `azure-synapse`, `azure-synapse-accesscontrol`, `azure-synapse-artifacts`, etc.

## Project folder structure

Before we start, we probably should get to know the project folder for [SDK repo](https://github.com/Azure/azure-sdk-for-python).

Normally, the folder structure would be something like:

- `sdk/{service_name}/{package_name}`:  **the PROJECT_ROOT folder**
  - `azure/{service_name}/{module_name}` : folder where generated code is.
  - `/tests`: folder of test files 
  - `/samples`: folder of sample files 
  - `azure-{service_name}-{module_name}`: package name. Usually, package name is same with part of **${PROJECT_ROOT} folder**. After release, you can find it in pypi. For example: you can find [azure-messaging-webpubsubservice](https://github.com/Azure/azure-sdk-for-python/tree/main/sdk/webpubsub/azure-messaging-webpubsubservice) in [pypi](https://pypi.org/project/azure-messaging-webpubsubservice/).
  - there are also some other files (like setup.py, README.md, etc) which are necessary for a complete package.

More details on the structure of Azure SDK repos is available in the [Azure SDK common repo](https://github.com/Azure/azure-sdk/blob/main/docs/policies/repostructure.md#sdk-directory-layout).

## How to generate SDK code with Dataplane Codegen and CADL

We are working on to automatically generate everything right now, but currently we still need some manual work to get a releasable package. Here're the steps of how to get the package.

1. **Configure python emitter in package.json**
   
   In Rest repo, There shall be `packages.json` that is in same folder with `main.cadl`. Add dependency for python emitter:
   
   ```json
   "dependencies": {
     ...
     "@azure-tools/cadl-python": "latest"
   },
   ```
   nit: you need to run `npm install` in this folder to install the package.

2. **Configure python emitter in cadl-project.yaml**

   In Rest repo, There shall be `cadl-project.yaml` where `main.cadl` of your service is. Configure python emitter with template:
   
   ```yaml
    emitters:
      "@azure-tools/cadl-python":
        "package-version": "1.0.0b1"
        "package-mode": "dataplane"
        "package-name": "{package_name}"
   ```
   Update `{package_name}` with your package name.
   
   nit: To avoid duplicated configuration, you can commit the change to Rest repo.

3. **Run cmd to generate the SDK**

   We need to configure `--output-dir` to put generated SDK code and `--output-dir` contains two parts: **{SDK_REPO_ROOT}** and **{PROJECT_ROOT}**. Step into folder where `main.cadl` is  and run the following cmd:
   ```
   cadl compile main.cadl --emit=@azure-tools/cadl-python --output-dir={your-output-path}
   ```
   nit: Assume **{SDK_REPO_ROOT}** is `D:\azure-sdk-for-python` and **{PROJECT_ROOT}** is `sdk\servicebus\azure-servicebus`, then it is `--output-dir=D:\azure-sdk-for-python\sdk\servicebus\azure-servicebus`
# What to do after generating the SDK code

The generated code is not enough to release at once and you need to update it for better usage experience. Please follow [What to do after generating the SDK code with codegen](https://github.com/Azure/azure-sdk-for-python/wiki/What-to-do-after-generating-the-SDK-code-with-codegen) to check the code. 
