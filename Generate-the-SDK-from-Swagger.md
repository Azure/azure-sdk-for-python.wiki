This tutorial explains how to use the [SwaggerToSdk](https://github.com/lmazuel/swagger-to-sdk) script to generate the Azure SDK for Python using [Swagger](http://swagger.io/) files.
Even though this tutorial is focusing in Python, this can be easily adapted to any language that is available in [Autorest](https://github.com/Azure/autorest/).

# Preliminary steps

- Install [Docker](https://docs.docker.com/engine/installation/) (this tutorial was tested on both Ubuntu and Windows).
- You need to clone the [RestAPI](https://github.com/Azure/azure-rest-api-specs) repository locally, or any fork/branch you want to use to generate the API. Let's assume that this is cloned in "D:/restapi" for this tutorial.
- You need a `swagger_to_sdk.json` file at the root of the repo where you want to generate the SDK. A [syntax description for the file](https://github.com/lmazuel/swagger-to-sdk#configuration-file-swagger_to_sdkjson) is available, as is an [example](https://github.com/Azure/azure-sdk-for-python/blob/master/swagger_to_sdk_config.json).
- Since the script commits for you to GitHub, you need a [GitHub token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/). Let's assume you put the token in the `GH_TOKEN` environment variable.

# Update a SDK with a Swagger already in use (i.e. Swagger file update)

- I want to create a branch called `update_all` (branched from `dev`) on the `Azure/azure-sdk-for-python` repository with all the possible updates.
```Shell
docker run --rm -v D:/restapi:/git-restapi -e GH_TOKEN lmazuel/swagger-to-sdk Azure/azure-sdk-for-python -v -o dev -b update_all
```

- I want to create a branch called "update_all" (branched from "dev") on the "Azure/azure-sdk-for-python" with only keyvault update.
```Shell
docker run --rm -v D:/restapi:/git-restapi -e GH_TOKEN lmazuel/swagger-to-sdk Azure/azure-sdk-for-python -v -o dev -b update_all -p keyvault
```

Note: the parameter to use for `-p` is the project name in your `swagger_to_sdk.json` file. Note that this option is using "startswith" matching rule, so `-p resource` will generate project `resource.features` + `resource.locks`, etc.

# Update a SDK with a new APIVersion on an existing package

- First, create a new branch (let's assume here `new_package_fabric`). Update your configuration file with the new Swagger. Push the branch on GitHub.
- Call the script specifying your already existing branch:
```Shell
docker run --rm -v D:/restapi:/git-restapi -e GH_TOKEN lmazuel/swagger-to-sdk Azure/azure-sdk-for-python -v -b new_package_fabric -p fabric
```

# Create a new package

- First, create a new branch (let's assume here `new_package_fabric`). Add your new Swagger in the configuration.
- [Install Cookiecutter](http://cookiecutter.readthedocs.io/en/latest/installation.html) (you will need [Python](https://www.python.org/) to do so) or learn how to use the [Cookiecutter Docker container](https://hub.docker.com/r/cookiecutter/cookiecutter/).
- Push the branch on GitHub.
- Use Cookiecutter to create an empty package with [this template](https://github.com/Azure/azure-sdk-for-python/tree/master/cookiecutter-swagger-package).
- Commit this new package to your branch.
- Call the script specifying your already existing branch:
```Shell
docker run --rm -v D:/restapi:/git-restapi -e GH_TOKEN lmazuel/swagger-to-sdk Azure/azure-sdk-for-python -v -b new_package_fabric -p fabric
```