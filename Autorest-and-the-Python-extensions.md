This page explains how to use Autorest to generate Python code from a Swagger file.

# Autorest options

## CodeGenerator / g
Specify the code generator to use. For Python, there is two generator `Python` and `Azure.Python`. `Azure.Python` should not be used for something else than Azure ARM RestAPI.

## AddCredentials
Use this parameter if your RestApi requires authentication to add the necessary classes in your `__init__` methods

## ClientName / name
Will change the name of the client class to instantiate:

     -name Foo

will implies python code:
```python
client = Foo(credentials, parameters)
```

## Header
Change the license information at the beginning of the generated file. Usual predefined value is MICROSOFT_MIT_NO_VERSION.

## Input / i
The Swagger file to generate

## Namespace / n
The package where you plan to put the code, used only for cross-reference in the Docstring. For instance, if you plan to release the generated code under the foo.bar package, use `-n foo.bar` to have correct Docstring content:
```python
:rtype: :class:`UsagePaged <foo.bar.models.UsagePaged>`
```

## OutputDirectory / o
By default generates into the "Generated" folder in the curren directory. You can change this behaviour.

## OutputFileName
Not supported by any Python extensions. Will fail the call to Autorest.

## PackageName / pn
Not supported by any Python extensions. Will be ignored silently.

## PackageVersion / pv
Change the `__version__` attribute of the generated package. This is also used inside the UserAgent. This is *NOT* send to the RestApi as parameter or something else.

## PayloadFlatteningThreshold / ft

