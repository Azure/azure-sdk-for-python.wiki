# Overview
This doc shows some common problems and resolution in CI.

# Problems and resolution

## Check spelling (cspell)
![image](https://user-images.githubusercontent.com/70930885/197914450-caa23c70-a2c0-4728-bb91-1bf2627cbb15.png)
For new service up error usually happens, just need to update [.vscode/cspell.json](https://github.com/Azure/azure-sdk-for-python/blob/main/.vscode/cspell.json) like [devcenter](https://github.com/Azure/azure-sdk-for-python/pull/26696/files#diff-d9f1a54e1f1a4c8324f4756f08a6af27671a3ae9312190d4a5fe981cc1722824)
![image](https://user-images.githubusercontent.com/70930885/197915155-6b895117-a734-4d87-a3ef-a28cb4bb5528.png)

## Pylint/Mypy/Pyright failure
![image](https://user-images.githubusercontent.com/70930885/205264209-7efc6fc3-a92c-4f51-93a3-1beaa2973949.png)
You can add package-name in `PYLINT_OPT_OUT`/`MYPY_OPT_OUT`/`PYRIGHT_OPT_OUT` of [environment_exclusions.py](https://github.com/Azure/azure-sdk-for-python/blob/main/tools/azure-sdk-tools/ci_tools/environment_exclusions.py) to skip the CI check like [this example](https://github.com/Azure/azure-sdk-for-python/pull/27795/commits/65337bd9aec37073f2d5a75366b83d98fc6cd5c5).

nit: **To keep python code robust, it is better to fix it according to hint instead of skipping the check**