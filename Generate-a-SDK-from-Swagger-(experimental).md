This document provides instructions and guidelines on how to generate a Python SDK from a Swagger file. This is experimental features that might fail.

# Step 1: Create a generation environment

- Install [Python 3.6](https://www.python.org/downloads/) (not an older version).

If you're discovering Python for the first time, we have great intros using [Notebooks on Azure](https://notebooks.azure.com/). Click the "Show me more samples" button to see them.

- You need to install Autorest: [aka.ms/autorest/install](http://aka.ms/autorest/install). **Minimal Autorest version is "2.0".** Please refer to the [Autorest CLI doc](https://github.com/Azure/autorest/blob/master/docs/user/cli.md) for details about parameters.

- Git clone the SDK repo or you own fork, open a CMD/Powershell/Bash window on that folder.
- `py -3.6 -m venv env3.6` # If this step fails, you probably don't have Python 3.6 installed.
- `source env3.6/bin/activate` # Bash only
- `.\env3.6\scripts\activate` # Powershell only
- `.\env3.6\scripts\activate.bat` # CMD only

Your invite should be prefixed by "(env3.6)"

- `pip install -r ./scripts/packaging_requirements.txt`
- `pip install git+https://github.com/lmazuel/swagger-to-sdk`

# Step 2: Generate your SDK

- `python ./scripts/build_sdk.py path_to_the_readme.md`

Examples:

- `python ./scripts/build_sdk.py https://raw.githubusercontent.com/Azure/azure-rest-api-specs/current/specification/hdinsight/resource-manager/readme.md`
- `python ./scripts/build_sdk.py d:/azure-rest-api-specs/specification/hdinsight/resource-manager/readme.md`
