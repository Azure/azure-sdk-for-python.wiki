### Note

These testing instructions are outdated. Please see https://github.com/Azure/azure-sdk-for-python/blob/main/doc/dev/tests.md
for the latest testing documentation.

# Overview

The doc will show how to add testcase for Dataplane Codegen SDK quickly.

# Setup your development environment

It is recommended to do your development work with the latest version of Python.

* Python 3.12: Use the [Python website](https://www.python.org/downloads/) or the one-click experience from the [Windows store](https://apps.microsoft.com/detail/9ncvdn91xzqp?hl=en-us&gl=US) (Windows only).

```cmd
C:\Users> python -m venv venv-sdk
C:\Users> venv-sdk\scripts\Activate.ps1       # PowerShell only
C:\Users> source venv-sdk/bin/activate    # Linux shell (Bash, ZSH, etc.) only
C:\Users> venv-sdk\scripts\activate.bat   # Windows CMD only
(venv-sdk)C:\Users>
```


# Dependency installation

Our SDK will have dependencies on other packages in the Azure Python SDK ecosystem. In order to run our tests and samples, we will need to setup our virtual environment to be able to find these external dependencies within the repo. We use the `dev_requirements.txt` ([template](https://github.com/Azure/azure-sdk-for-python/blob/main/sdk/template/azure-template/dev_requirements.txt)) to list these dependencies as relative paths (along with any other external packages that should be installed from [Pypi](https://pypi.org/)).
The libraries currently listed in this file include `azure-core` and `azure-identity` as well as some internal tooling packages and our testing framework libraries.
These dependencies can be installed with the following command:

```cmd
(venv-sdk)azure-sdk-for-python\sdk\my-directory\my-library> pip install pytest
(venv-sdk)azure-sdk-for-python\sdk\my-directory\my-library> pip install -r dev_requirements.txt
```

Next we will install our Python SDK to the virtual environment as an 'editable install' - this means that as we work on the implementation, we will be able to run the package as it develops, as opposed to having to periodically rebuild and reinstall.

```cmd
(venv-sdk)azure-sdk-for-python\sdk\my-directory\my-library> pip install -e .
```

# Prepare credentials

Use the `AzureRecordedTestCase.get_credential()` method in tests to fetch a client credential (see example below). See our [main test documentation](https://github.com/Azure/azure-sdk-for-python/blob/main/doc/dev/tests.md#configure-test-variables) for more details.

# Writing New Tests

In the `tests` directory create a file with the naming pattern `test_<what_you_are_testing>.py`. The base of each testing file will be roughly the same:

1. Create Live Resources in [Azure portal](https://portal.azure.com/)

2. Log into a development tool with your Azure account (e.g. log into Azure PowerShell with `Connect-AzAccount`)

3. Write your test with the following structure

```python
import functools
import pytest

from devtools_testutils import AzureRecordedTestCase, PowerShellPreparer, recorded_by_proxy
from azure.schemaregistry import SchemaRegistryClient

SchemaRegistryPreparer = functools.partial(
    PowerShellPreparer, 'schemaregistry',
    schemaregistry_endpoint="fake_resource.servicebus.windows.net/",
    schemaregistry_group="fakegroup"
)

class TestSchemaRegistry(AzureRecordedTestCase):

# Start with any helper functions you might need, for example a client creation method:
    def create_client(self, endpoint):
        credential = self.get_credential(SchemaRegistryClient)
        client = self.create_client_from_credential(SchemaRegistryClient, credential=credential, endpoint=endpoint)
        return client

    ...

# Write your tests
class TestSchemaRegistryCase(TestSchemaRegistry):
    @SchemaRegistryPreparer()
    @recorded_by_proxy
    def test_client_creation(self, schemaregistry_endpoint):
        client = self.create_client(schemaregistry_endpoint)
        assert client is not None

```
**nit: test class name begins with `Test` and test case name begins with `test_`**

4. Create a `conftest.py` file within your package's test directory (`sdk/{service}/{package}/tests`), and inside it add a session-level fixture that accepts the `test_proxy` fixture as a parameter (and has `autouse` set to True):

```python
import pytest

# autouse=True will trigger this fixture on each pytest run, even if it's not explicitly used by a test method
# test_proxy auto-starts the test proxy
# patch_sleep and patch_async_sleep streamline tests by disabling wait times during LRO polling
@pytest.fixture(scope="session", autouse=True)
def start_proxy(test_proxy, patch_sleep, patch_async_sleep):
    return
```

5. Set the environment variables with real value in `.env` file which shall be put in same folder with `azure-sdk-for-python` repo. The format is like:

```
AZURE_TEST_RUN_LIVE=true
AZURE_TEST_USE_PWSH_AUTH=true
SCHEMAREGISTRY_SUBSCRIPTION_ID=0000000000000000000000000000
SCHEMAREGISTRY_TENANT_ID=000000000000000000000000000
SCHEMAREGISTRY_CLIENT_ID=0000000000000000000000000000
SCHEMAREGISTRY_CLIENT_SECRET=000000000000000000000000000
SCHEMAREGISTRY_ENDPOINT=real_resource.servicebus.windows.net
SCHEMAREGISTRY_GROUP=realgroup
```

```
|_ azure-sdk-for-python
|_ .env
```

6. Run and record the test

   From your terminal run the `pytest` command to run all the tests that you have written so far.

   ```
   (venv-sdk)azure-sdk-for-python\sdk\my-directory\my-library> pytest
   ```

   Your update should run smooth and have green dots representing passing tests. Now if you look at the contents of your `tests` directory there should be a new directory called `recording` with four `.json` files. Each `json` file is a recording for a single test. To run a test in playback mode change the `AZURE_TEST_RUN_LIVE` in .env to `false` and rerun the tests with the same command. The test infrastructure will use the automatically created `.json` recordings to mock the HTTP traffic and run the tests.

7. Hide sensitive info in recordings for security

   Please follow the [Sanitize secrets](https://github.com/Azure/azure-sdk-for-python/blob/main/doc/dev/tests.md#sanitize-secrets) documentation to avoid exposing secrets; you can also refer to [other services](https://github.com/Azure/azure-sdk-for-python/blob/main/sdk/loadtestservice/azure-developer-loadtesting/tests/conftest.py).

8. Migrate recording files out of SDK repo

   Please follow [recording_migration_guide](https://github.com/Azure/azure-sdk-for-python/blob/main/doc/dev/recording_migration_guide.md) to migrate the files out of SDK repo. If it has been complete, please follow [update-test-recordings](https://github.com/Azure/azure-sdk-for-python/blob/main/doc/dev/tests.md#update-test-recordings) to push your updated recording files.

8. Update ci.yml

   Please add `TestProxy: true` between `ServiceDirectory` and `Artifacts:` if it is not defined in ci.yml like [here](https://github.com/Azure/azure-sdk-for-python/blob/0e104a6c129c6c59309d4bfbe2d525dc1b71c1a7/sdk/purview/ci.yml#L31)

# An example test

An example test for schemaregistry looks like:

```python
class TestSchemaRegistryCase(TestSchemaRegistry):

    ...
    @SchemaRegistryPreparer()
    @recorded_by_proxy
    def test_schema_basic(self, schemaregistry_endpoint, schemaregistry_group):
        client = self.create_client(schemaregistry_endpoint)
        schema_name = self.get_resource_name('test-schema-basic')
        schema_str = """{"namespace":"example.avro","type":"record","name":"User","fields":[{"name":"name","type":"string"},{"name":"favorite_number","type":["int","null"]},{"name":"favorite_color","type":["string","null"]}]}"""
        serialization_type = "Avro"
        schema_properties = client.register_schema(schemaregistry_group, schema_name, serialization_type, schema_str)

        assert schema_properties.schema_id is not None
        assert schema_properties.location is not None
        assert schema_properties.location_by_id is not None
        assert schema_properties.version is 1
        assert schema_properties.serialization_type == "Avro"

        with pytest.raises(HttpResponseError):
            client.get_schema('a' * 32)
```

# Note
For more info about test, please refer to https://github.com/Azure/azure-sdk-for-python/blob/main/doc/dev/tests.md