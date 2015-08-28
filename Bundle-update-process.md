When a new release of a bundled package is out, such as azure-storage,
the azure package must be updated to include the updated version of the
bundled package.

Update version of updated bundled package in 
- https://github.com/Azure/azure-sdk-for-python/blob/master/azure/setup.py
- https://github.com/Azure/azure-sdk-for-python/blob/master/azure/README.rst

The azure package needs to have its version incremented. This is done
based on what type of changes goes into the bundled packages.
See [http://semver.org/](http://semver.org/) for how to increment.

Update azure version in:
- https://github.com/Azure/azure-sdk-for-python/blob/master/azure/setup.py

Update azure version in:
- https://github.com/Azure/azure-sdk-for-python/blob/master/doc/conf.py

Update azure changelog in:
- https://github.com/Azure/azure-sdk-for-python/blob/master/ChangeLog.txt

