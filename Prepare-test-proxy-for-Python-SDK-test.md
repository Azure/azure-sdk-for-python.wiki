When you run SDK test for first time, please follow the steps to prepare environment:

## 1. Install [docker](https://docs.docker.com/get-docker/)
## 2. Step into azure-sdk-for-python directory and run cmd:
```
.\eng\common\testproxy\docker-start-proxy.ps1 "start"
```
## 3. Setup certificate

Assume your virtual environment folder is `D:\venv-python`, paste content of [dotnet-devcert.crt](https://github.com/Azure/azure-sdk-for-python/blob/main/eng/common/testproxy/dotnet-devcert.crt) at the bottom of `D:\venv-python\Lib\site-packages\certifi\cacert.pem`