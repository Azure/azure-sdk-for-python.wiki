Getting Started - Generate SDK With Dataplane Codegen and Typespec
================================================================

Note: if you’re still generating SDK from Swagger with DPG, please read [Dataplane Codegen Quick Start For Swagger](https://github.com/Azure/azure-sdk-for-python/wiki/Dataplane-Codegen-Quick-Start-For-Swagger)

# Support

For more questions and general overview of the process, please refer to https://aka.ms/azsdk/dpcodegen 

# Prerequisites

- Python 3.7 or later is required
  - [download for windows](https://www.python.org/downloads/windows/)
  - linux
    - sudo apt install python3
    - sudo apt install python3-pip
    - sudo apt install python3.{?}-venv explicitly if needed

- [Node.js 16 LTS](https://nodejs.org/en/download/) or later is required

- [Powershell 7+ on Windows](https://aka.ms/PSWindows). Also available on [Linux](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-linux).

## Setup your repo

- Fork and clone the [azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) repo (we call it's name `SDK repo` and it's absolute path)

- Create a branch in SDK repo to work in

- Make sure your typespec definition is merged into `main` branch of [public rest repo](https://github.com/Azure/azure-rest-api-specs) (we call it `rest repo`)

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
- `/azure/{service_name}/{module_name}` : folder where generated code is.
- `/tests`: folder of test files 
- `/samples`: folder of sample files 
- `azure-{service_name}-{module_name}`: package name. Usually, package name is same with part of **${PROJECT_ROOT} folder**. After release, you can find it in pypi. For example: you can find [azure-messaging-webpubsubservice](https://github.com/Azure/azure-sdk-for-python/tree/main/sdk/webpubsub/azure-messaging-webpubsubservice) in [pypi](https://pypi.org/project/azure-messaging-webpubsubservice/).
- there are also some other files (like setup.py, README.md, etc.) which are necessary for a complete package.

More details on the structure of Azure SDK repos is available in the [Azure SDK common repo](https://github.com/Azure/azure-sdk/blob/main/docs/policies/repostructure.md#sdk-directory-layout).

## How to generate SDK code with Dataplane Codegen

We are working on to automatically generate everything right now, but currently we still need some manual work to get a releasable package. Here're the steps of how to get the package.

### 1. Configure python emitter in tspconfig.yaml

In `rest repo`, there shall be `tspconfig.yaml` where `main.tsp` of your service is. Make sure there are configuration for Python SDK like:

```yaml
parameters:
  "python-sdk-folder":
    default: "{cwd}/azure-sdk-for-python/"
  "service-directory-name":
    default: "YOUR_SERVICE_DIRECRORY"

emit: [
  "@azure-tools/typespec-python",
]

options:
  "@azure-tools/typespec-python":
    "package-mode": "dataplane"
    "package-name": "YOUR_PACKAGE_NAME"
    "emitter-output-dir": "{python-sdk-folder}/sdk/{service-directory-name}/{package-name}"
```

`YOUR_PACKAGE_NAME` is your package name; `YOUR_SERVICE_DIRECRORY` is SDK directory name. For example, assume that package name is "azure-ai-anomalydetector" and you want to put it in folder "azure-sdk-for-python/sdk/anomalydetector", then "YOUR_PACKAGE_NAME" is "azure-ai-anomalydetector" and "YOUR_SERVICE_DIRECRORY" is "anomalydetector"

### 2. **Configure tsp-location.yaml**

Make sure there are [tsp-location.yaml](https://github.com/Azure/azure-sdk-tools/blob/main/doc/common/Typespec-Project-Scripts.md#tsp-locationyaml) under your local `emitter-output-dir`(For new service, you may need to create the folder if it doesn't exist). Example:

```yaml
cleanup: false
commit: 75ece9197dbac70ac0ba651c53a79c1841944be2
directory: specification/cognitiveservices/AnomalyDetector
repo: Azure/azure-rest-api-specs
```

### 3. **Run cmd to generate the SDK**

Step into root folder of `SDK repo` and replace `YOUR_TARGET_SDK_FOLDER` with your real SDK folder (like "sdk\anomalydetector\azure-ai-anomalydetector"), then run. Be sure you have Powershell 7+ (https://aka.ms/PSWindows)

``` yaml
PS D:\dev\azure-sdk-for-python> pwsh eng\common\scripts\TypeSpec-Project-Sync.ps1 YOUR_TARGET_SDK_FOLDER
PS D:\dev\azure-sdk-for-python> pwsh eng\common\scripts\TypeSpec-Project-Generate.ps1 YOUR_TARGET_SDK_FOLDER
```

# What to do after generating the SDK code

The generated code is not enough to release at once and you need to update it for better usage experience. Please follow [What to do after generating the SDK code with codegen](https://github.com/Azure/azure-sdk-for-python/wiki/What-to-do-after-generating-the-SDK-code-with-codegen) to check the code. 
