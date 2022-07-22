# Overview
This doc shows some common problems and resolution in CI.

# Problems and resolution
## Analyze dependencies
![image](https://user-images.githubusercontent.com/70930885/180352458-a0656ecf-6177-4163-a9fe-acaafe434939.png)
When dependencies of `setup.py` is updated and it is inconsistent with `frozen requirement`, CI will report the up error. The resolution is to update [shared_requirements.txt](https://github.com/Azure/azure-sdk-for-python/blob/main/shared_requirements.txt). CI will shows the package name and your new dependency, so just need to add new line at the bottom of the file like: `#override {{package_name}} {{new_dependency}}`(if the line already exists, just need to update the `new_dependency`). with the up example, the added or updated item shall be `#override azure-developer-loadtesting azure-core<2.0.0,>=1.24.0`