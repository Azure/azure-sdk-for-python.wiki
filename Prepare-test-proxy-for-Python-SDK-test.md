When you run SDK tests for the first time, please follow these steps to prepare your environment:

## 1. Install [Docker](https://docs.docker.com/get-docker/)
**Note:** This step can be skipped as of March 23, 2023 if your local repository is up-to-date with the `azure-sdk-for-python` repo. PR [#28941](https://github.com/Azure/azure-sdk-for-python/pull/28941) dropped the Docker requirement for running the test proxy.

## 2. Trust the test proxy certificate
The test proxy uses a self-signed certificate to communicate with HTTPS. Follow the general setup instructions [here](https://github.com/Azure/azure-sdk-tools/blob/main/tools/test-proxy/documentation/test-proxy/trusting-cert-per-language.md#generally) to trust this certificate locally.

If your local repository is up-to-date with the `azure-sdk-for-python` repo as of March 23, 2023, this setup should be sufficient. Otherwise, you'll need to run the [Python-specific setup instructions](https://github.com/Azure/azure-sdk-tools/blob/main/tools/test-proxy/documentation/test-proxy/trusting-cert-per-language.md#python) as well.

## 3. Configure automatic test proxy startup
The test proxy tool needs to be running in order for tests to use recordings; this can be done automatically through a `conftest.py` file. Refer to the [test proxy startup instructions](https://github.com/Azure/azure-sdk-for-python/blob/main/doc/dev/tests.md#start-the-test-proxy-server) in the repository's [general testing guide](https://github.com/Azure/azure-sdk-for-python/blob/main/doc/dev/tests.md) to configure this functionality.
