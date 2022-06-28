# Overview

This doc shows how to generate docs like [azure-sdk site](https://azuresdkdocs.blob.core.windows.net/$web/python/azure-synapse-accesscontrol/0.7.0/azure.synapse.accesscontrol.operations.html)

# Prerequisites
- python 3.7+

# Steps
Assuming you have a project that the structure is like:
```
Project
|__azure
|  |_...
|__setup.py
```
(1) create virtual environment, please refer to [venv](https://github.com/Azure/azure-sdk-for-python/wiki/Dataplane-Codegen-Quick-Start-with-tools#prepare-python-dev-environmentwindows) 

(2) step into `Project`, download [docs.zip](https://github.com/Azure/azure-sdk-for-python/files/9000891/docs.zip) and decompress it

(3) install your `Project` locally
```
pip install -e .
```

(3) setp into `docs` and install dependency:
```
pip install -r requirements.txt
```
(4) set environment variable:
```
$env:SPHINX_APIDOC_OPTIONS="members,undoc-members,inherited-members"
```

(5) build doc api:
```
sphinx-apidoc -f -o . ..\azure
```
(6) generate html doc
```
sphinx-build -b html . _build
```
Then you can find there will be `index.html` in folder `_build`. Every time when you update your sdk code, just repeat (5) and (6) to update the doc