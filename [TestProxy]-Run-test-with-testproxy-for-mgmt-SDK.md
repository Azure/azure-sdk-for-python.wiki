Getting Started - Run test with testproxy for mgmt SDK
================================================================

# Prerequisites

- [Python 3.7](https://www.python.org/downloads/windows/) or later is required

- [Docker](https://www.docker.com/get-started)


- create virtual environment

  ```
  python -m venv venv
  .\venv-dev\Scripts\Activate.ps1
  ```

- prepare SDK repo if needed

  ```
  git clone https://github.com/Azure/azure-sdk-for-python.git
  ```

- prepare TestProxy if needed. ([more details](https://github.com/Azure/azure-sdk-for-python/blob/main/doc/dev/test_proxy_migration_guide.md#powershell))
  
  Run the following command to download and run the docker image with Testproxy.
  ```
  .\eng\common\testproxy\docker-start-proxy.ps1 "start"
  ```

# How to Run Test

- Setting environment variables

  run following command
  ```
  set AZURE_TENANT_ID="xxxxxxxxxxxxxxxx"
  set AZURE_CLIENT_ID="xxxxxxxxxxxxxxxx"
  set AZURE_CLIENT_SECRET="xxxxxxxxxxxxxxxx"
  set AZURE_SUBSCRIPTION_ID="xxxxxxxxxxxxxxxx"
  ```

- Setting the necessary configuration
  
  1. Copy [mgmt_settings_real_.py](https://github.com/msyyc/azure-sdk-for-python/blob/auto-migrate-testcases/scripts/migrate_testcases/mgmt_settings_real_.py) `tools\azure-sdk-tools\devtools_testutils` and name it `mgmt_settings_real.py`

  2. Change the `SUBSCRIPTION_ID`, `CLIENT_ID`, `CLIENT_SECRET`, `TENANT_ID` variabless on lines 13 to 18 of this file.
  

- Preparation dependence

  Go to the directory for test.Like this:`D:\azure-sdk-for-python\sdk\servicebus\azure-mgmt-servicebus`

  And run command:
  ```
  pip install -r dev_requirements.txt
  pip install -e .
  ```

- Add test proxy certificate

  Copy [certificate](https://github.com/Azure/azure-sdk-for-python/blob/main/eng/common/testproxy/dotnet-devcert.crt) to `cacert.pem` in `venv\Lib\site-packages\certifi\`

- Then run test command. Like this:
  ```
  (venv) D:\azure-sdk-for-python\sdk\servicebus\azure-mgmt-servicebus>pytest tests
  ```

- Check the test results
![MicrosoftTeams-image (4)](https://user-images.githubusercontent.com/51037443/155467310-9a60232c-a140-45d2-8bce-c0103d71f22f.png)

- Complete migration guide

  FYR: https://github.com/Azure/azure-sdk-for-python/blob/main/doc/dev/test_proxy_migration_guide.md#guide-for-migrating-to-the-test-proxy-from-vcrpy



