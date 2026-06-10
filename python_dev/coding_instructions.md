# Python Coding Instructions

## Use Custom Types for Validated Data

When a value has constraints beyond its primitive type (format, length, range), make it a class that validates on construction. Pass the class around instead of the primitive — if you have an instance, you already know it's valid.

```python
import re

class ResourceId(str):
    _PATTERN = re.compile(r'^[a-z0-9]{32}$')

    def __new__(cls, value: str) -> "ResourceId":
        if not cls._PATTERN.match(value):
            raise ValueError(f"Invalid ResourceId: {value!r}")
        return super().__new__(cls, value)
```

Because `ResourceId` extends `str`, it works anywhere a plain string does — no unwrapping needed.

```python
# Validation happens once, at the boundary
def get_user(user_id: ResourceId) -> User: ...

uid = ResourceId("a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4")  # validates here
get_user(uid)   # no re-validation needed
get_user("bad") # type checker flags this; runtime raises if bypassed
```

Apply this pattern especially at system boundaries (API input, config loading, deserialization) so the rest of the codebase works with guaranteed-valid values.

## Use Pydantic for Input Data Models

For structured input data (API payloads, config, deserialized objects), use [Pydantic](https://docs.pydantic.dev) instead of plain dataclasses or dicts. Pydantic validates and coerces fields automatically when the model is instantiated.

```python
from pydantic import BaseModel, EmailStr
from datetime import date

class CreateUserRequest(BaseModel):
    name: str
    email: EmailStr
    date_of_birth: date

# Validation runs here — raises ValidationError with clear field-level messages if invalid
req = CreateUserRequest(name="Alice", email="alice@example.com", date_of_birth="1990-05-15")
```

Combine with custom types: annotate a field with `ResourceId` and Pydantic will run its constructor as part of validation.

```python
class GetUserRequest(BaseModel):
    user_id: ResourceId
```

Use Pydantic models at every external boundary.