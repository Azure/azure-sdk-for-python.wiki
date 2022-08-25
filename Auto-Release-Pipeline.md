# Overview
We can use [auto-release pipeline](https://dev.azure.com/azure-sdk/internal/_build?definitionId=2500&_a=summary) to generate PR in [SDK repo](https://github.com/Azure/azure-sdk-for-python/pulls).

# Introduction for variables
## `DEBUG_REST_BRANCH` and `DEBUG_SDK_BRANCH`
With `DEBUG_REST_BRANCH` and `DEBUG_SDK_BRANCH`, pipeline will checkout target branch of SDK repo to generate SDK code with target branch of [rest repo](https://github.com/Azure/azure-rest-api-specs). Default value is `Azure:main`. Here is [example link](https://dev.azure.com/azure-sdk/internal/_build/results?buildId=1805494&view=results)