# Overview
This doc shows some common issues that users who use Python SDK or Python SDK codegen tool may meet.

## Duplicated Models
TypeSpec permits defining models with the same name in different namespaces:

```typespec
namespace Service;

model Foo {
  prop: string;
}

namespace SubService {
  model Foo {
    name: string;
  }
}
```

During Python SDK generation, all models surface in a single Python package namespace. Identical model names collide, so one must be renamed.

To resolve this, apply the `@clientName` decorator in `client.tsp` to give a distinct Python name:

```python
# In client.tsp add:
# @@clientName(Service.SubService.Foo, "SubFoo", "python");

# Generated Python code (models/_models.py):
class Foo:
    ...  # from Service.Foo

class SubFoo:
    ...  # renamed from Service.SubService.Foo

# Usage
from service.models import Foo, SubFoo

foo = Foo(prop="hello")
subfoo = SubFoo(name="world")
```