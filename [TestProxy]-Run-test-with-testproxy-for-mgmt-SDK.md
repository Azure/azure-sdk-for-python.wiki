Getting Started - Run test with testproxy for mgmt SDK
================================================================

# Prerequisites

- [Python 3.7](https://www.python.org/downloads/windows/) or later is required

- [Docker](https://www.docker.com/get-started)


- create virtual environment

  ```
  python -m venv venv-dev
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



