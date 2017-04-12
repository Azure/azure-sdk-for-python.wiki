The document provides instructions and guidelines on how to generate a Python SDK from a Swagger file. 

# Step 1: You're testing Python only

- You need to install Autorest: [aka.ms/autorest/install](aka.ms/autorest/install)
- To call Autorest, you need the following options:

  - Required parameter: `-ft 2`
  - If your endpoint is ARM, 

     - add `-g Azure.Python`
 
  - If not:
    
     - add `-g Python`
     - If your client _might_ ask authentication, add `-AddCredentials true`

Example: `autorest --version=latest -i myswagger.json -g Azure.Python -ft 2`

And that's it, you have Python code ready to test. Note that this generation is for testing only and should not be sent to a customer or publish to PyPI.

# Step 2: You want a real package to release

First, your Swagger needs to ab at least a PR in the [official Microsoft Swagger RestAPI repo](https://github.com/Azure/azure-rest-api-specs). This allows to determine the name of your future package.

- If your root folder is prefixed by `àrm-`:
  - Your package name will be prefixed by `azure-mgmt-`
  - Your namespace will `azure.mgmt`
- If not:
  - Your package name will be prefixed by `azure-`
  - Your namespace will `azure`

Example, the `arm-compute` folder will create the package `azure-mgmt-compute` and will contain the namespace `azure.mgmt.compute`.

Let's assume from now that your Swagger is in `arm-compute`

To call Autorest, you need the following options:

  - Required parameters: 

      `-ft 2 -Header MICROSOFT_MIT_NO_VERSION -Namespace azure.mgmt.compute -PackageName azure-mgmt-compute`

  - If your endpoint is ARM, 

     - add `-g Azure.Python`
 
  - If not:
    
     - add `-g Python`
     - If your client _might_ ask authentication, add `-AddCredentials true`