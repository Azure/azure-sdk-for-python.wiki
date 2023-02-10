When you run SDK test for first time, please follow the steps to prepare environment:

## 1. Install [docker](https://docs.docker.com/get-docker/)
## 2. Step into azure-sdk-for-python directory and run cmd:
```
.\eng\common\testproxy\docker-start-proxy.ps1 "start"
```
## 3. Setup certificate
Run cmd:
```
python scripts\devops_tasks\trust_proxy_cert.py
```
The script will output like:
```
Set the following certificate paths:
        SSL_CERT_DIR=C:\<YOUR DIRECTORY>\azure-sdk-for-python\.certificate
        REQUESTS_CA_BUNDLE=C:\<YOUR DIRECTORY>\azure-sdk-for-python\.certificate\dotnet-devcert.pem
```
Persistently set these environment variables. In a Windows Powershell command prompt as an administrator, use the SETX command (not the SET command) to set these variables. Using the example above, you would run:
```
SETX SSL_CERT_DIR "C:\<YOUR DIRECTORY>\azure-sdk-for-python\.certificate"
SETX REQUESTS_CA_BUNDLE "C:\<YOUR DIRECTORY>\azure-sdk-for-python\.certificate\dotnet-devcert.pem"
```
For more details, please refer to https://github.com/Azure/azure-sdk-tools/blob/main/tools/test-proxy/documentation/test-proxy/trusting-cert-per-language.md#python.
