# Pydantic and FastAPI: Deep Dive

## Table of Contents

1. [What is Pydantic?](#what-is-pydantic)
2. [What is FastAPI?](#what-is-fastapi)
3. [The Relationship](#the-relationship-between-pydantic-and-fastapi)
4. [Core Pydantic Concepts](#core-pydantic-concepts)
5. [Pydantic in This Project](#pydantic-in-this-project)
6. [Advanced Features](#advanced-pydantic-features)
7. [FastAPI vs Django Ninja](#fastapi-vs-django-ninja)
8. [Migration and Best Practices](#migration-and-best-practices)

---

## What is Pydantic?

**Pydantic** is a data validation and settings management library using Python
type hints. It's one of the most popular Python libraries, with over 100 million
downloads per month.

### Core Purpose

Pydantic provides:

- **Runtime type checking** - Validates data matches declared types
- **Data parsing** - Converts input data to correct types
- **Data serialization** - Converts Python objects to JSON/dict
- **Clear error messages** - Detailed validation errors
- **IDE support** - Full autocomplete and type checking

### Version in This Project

This project uses **Pydantic 2.7.0** (see `requirements.txt:32`), which is a
major rewrite from v1:

- Written in Rust (via `pydantic-core`) for 5-50x faster performance
- Better error messages
- Improved JSON schema generation
- More flexible validation

---

## What is FastAPI?

**FastAPI** is a modern, high-performance web framework for building APIs with
Python 3.7+.

### Key Features

1. **Fast**: Very high performance, on par with NodeJS and Go
2. **Fast to code**: Increase development speed by 200-300%
3. **Fewer bugs**: Reduce human errors by ~40%
4. **Intuitive**: Great editor support with autocomplete
5. **Easy**: Designed to be easy to learn and use
6. **Short**: Minimize code duplication
7. **Robust**: Production-ready with automatic documentation
8. **Standards-based**: Based on OpenAPI and JSON Schema

### Example FastAPI Application

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float
    is_offer: bool = False

@app.get("/")
def read_root():
    return {"Hello": "World"}

@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "q": q}

@app.post("/items/")
def create_item(item: Item):
    return {"name": item.name, "price": item.price}
```

Run with: `uvicorn main:app --reload`

Visit:

- `http://localhost:8000/items/5?q=test` - API endpoint
- `http://localhost:8000/docs` - Interactive Swagger UI (automatic!)
- `http://localhost:8000/redoc` - Alternative ReDoc documentation

---

## The Relationship Between Pydantic and FastAPI

### Pydantic Powers FastAPI

FastAPI is **built on top of Pydantic**. The relationship:

```
┌─────────────────────────────────────┐
│         Your API Code               │
│  (routes, business logic)           │
├─────────────────────────────────────┤
│         FastAPI                     │
│  (routing, OpenAPI, ASGI)           │
├─────────────────────────────────────┤
│         Pydantic                    │
│  (validation, serialization)        │
├─────────────────────────────────────┤
│    Starlette (ASGI framework)       │
└─────────────────────────────────────┘
```

**FastAPI uses Pydantic for:**

- Request body validation
- Query parameter validation
- Path parameter validation
- Response serialization
- OpenAPI schema generation
- Automatic documentation

**You can use Pydantic without FastAPI** (like this project does with Django
Ninja).

---

## Core Pydantic Concepts

### 1. BaseModel - The Foundation

All Pydantic models inherit from `BaseModel`:

```python
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    email: str
    is_active: bool = True  # Default value
```

**What this gives you:**

```python
# Valid input - works!
user = User(id=1, name="Alice", email="alice@example.com")
print(user.id)  # 1
print(user.is_active)  # True (default)

# Type coercion - converts "123" to 123
user = User(id="123", name="Bob", email="bob@example.com")
print(user.id)  # 123 (int)
print(type(user.id))  # <class 'int'>

# Invalid input - raises ValidationError
try:
    user = User(id="not_a_number", name="Charlie", email="charlie@example.com")
except ValidationError as e:
    print(e)
    # Detailed error:
    # 1 validation error for User
    # id
    #   Input should be a valid integer [type=int_parsing]
```

### 2. Field Validation

Add constraints to fields:

```python
from pydantic import BaseModel, Field

class Product(BaseModel):
    name: str = Field(..., min_length=1, max_length=100)
    price: float = Field(..., gt=0, description="Price must be positive")
    quantity: int = Field(default=0, ge=0, le=10000)
    tags: list[str] = Field(default_factory=list)
```

**Field constraints:**

- `gt`, `ge`, `lt`, `le` - Numeric comparisons (greater than, etc.)
- `min_length`, `max_length` - String/list length
- `pattern` - Regex pattern matching
- `examples` - Example values for documentation
- `description` - Documentation string

### 3. Type Validation

Pydantic validates complex types:

```python
from datetime import datetime
from pydantic import BaseModel, HttpUrl, EmailStr

class Event(BaseModel):
    name: str
    timestamp: datetime  # Parses ISO format strings
    url: HttpUrl  # Validates URLs
    attendees: list[str]  # List of strings
    metadata: dict[str, int]  # Dict with str keys, int values
    tags: set[str]  # Set of unique strings
```

**Example usage:**

```python
event = Event(
    name="Conference",
    timestamp="2024-01-15T10:00:00",  # String parsed to datetime
    url="https://example.com",
    attendees=["Alice", "Bob"],
    metadata={"capacity": 100, "registered": 75},
    tags=["tech", "networking", "tech"]  # Duplicates removed
)

print(type(event.timestamp))  # <class 'datetime.datetime'>
print(event.tags)  # {'tech', 'networking'}
```

### 4. Custom Validators

Add custom validation logic:

```python
from pydantic import BaseModel, field_validator, model_validator

class Password(BaseModel):
    password: str
    password_confirm: str

    @field_validator('password')
    @classmethod
    def password_strength(cls, v: str) -> str:
        if len(v) < 8:
            raise ValueError('Password must be at least 8 characters')
        if not any(c.isupper() for c in v):
            raise ValueError('Password must contain uppercase letter')
        return v

    @model_validator(mode='after')
    def passwords_match(self):
        if self.password != self.password_confirm:
            raise ValueError('Passwords do not match')
        return self
```

### 5. Serialization

Convert models to dict/JSON:

```python
user = User(id=1, name="Alice", email="alice@example.com")

# To dictionary
user_dict = user.model_dump()
# {'id': 1, 'name': 'Alice', 'email': 'alice@example.com', 'is_active': True}

# To JSON
user_json = user.model_dump_json()
# '{"id":1,"name":"Alice","email":"alice@example.com","is_active":true}'

# Exclude fields
user.model_dump(exclude={'email'})
# {'id': 1, 'name': 'Alice', 'is_active': True}

# Include only specific fields
user.model_dump(include={'id', 'name'})
# {'id': 1, 'name': 'Alice'}
```

### 6. Nested Models

Models can contain other models:

```python
class Address(BaseModel):
    street: str
    city: str
    country: str

class User(BaseModel):
    name: str
    address: Address  # Nested model

user = User(
    name="Alice",
    address={
        "street": "123 Main St",
        "city": "Springfield",
        "country": "USA"
    }
)

print(user.address.city)  # "Springfield"
```

---

## Pydantic in This Project

This project extensively uses Pydantic 2.7 in `snodas/types.py`. Let's explore
real examples:

### 1. Custom Type Definitions with Annotated

**Date Validation** (`types.py:51-63`):

```python
from datetime import date
from typing import Annotated
from pydantic import PlainValidator, WithJsonSchema

def to_date(value: str) -> date:
    return datetime.strptime(
        value.replace('-', ''),
        '%Y%m%d',
    ).astimezone(UTC).date()

Date = Annotated[
    date,
    PlainValidator(to_date),
    WithJsonSchema({
        'type': 'string',
        'pattern': f'^{DATE}$',
        'example': '20230414',
        'description': 'Date in YYYYMMDD format',
    }, mode='validation'),
]
```

**What this does:**

- Accepts dates as `"20230414"` or `"2023-04-14"`
- Converts to Python `date` object
- Generates OpenAPI schema with pattern and example
- Used throughout API: `start_date: Date`

**Station Triplet Validation** (`types.py:65-76`):

```python
StationTriplet = Annotated[
    str,
    Field(pattern=f'^{STATION_TRIPLET}$'),
    WithJsonSchema({
        'example': '12354500:MT:USGS',
    }, mode='validation'),
]
```

- Validates format: `"StationID:State:Agency"`
- Example: `"335:CO:SNTL"` (SNOTEL station in Colorado)
- Regex ensures correct format

**Constrained Integers** (`types.py:78-96`):

```python
Month = Annotated[int, Field(..., ge=1, le=12)]
Day = Annotated[int, Field(..., ge=1, le=31)]
Year = Annotated[int, Field(..., ge=1, le=9999)]
Zoom = Annotated[int, Field(..., ge=0, le=15)]
```

- Type-safe month (1-12), day (1-31), year (1-9999)
- Zoom level (0-15) for map tiles
- Automatic validation in API endpoints

### 2. GeoJSON Models

**Point Geometry** (`types.py:119-125`):

```python
class Point(BaseModel):
    type: Literal['Point'] = 'Point'
    coordinates: tuple[float, float] = Field(
        ...,
        examples=[(-115.087346, 47.301864)],
    )
```

- `Literal['Point']` - Type must be exactly `"Point"`
- Auto-defaults to `"Point"` for serialization
- Coordinates as `(longitude, latitude)` tuple

**PourPoint Feature** (`types.py:127-239`):

```python
class PourPoint(BaseModel):
    type: Literal['Feature'] = 'Feature'
    id: int = Field(..., gt=0, examples=[1])
    geometry: Point
    properties: PourPointProperties
    links: list[Link] = []

    def build_links(
        self: Self,
        request: HttpRequest,
        api: NinjaAPI,
        full: bool = False,
        from_triplet: bool = False,
    ) -> Self:
        # ... builds HATEOAS links
        return self
```

**What's powerful here:**

- Nested models (`geometry: Point`, `properties: PourPointProperties`)
- Custom methods on Pydantic models (`build_links`)
- Type-safe GeoJSON structure
- Auto-generates OpenAPI schema matching GeoJSON spec

### 3. Field Serializers

**Custom Serialization** (`types.py:108-110`):

```python
class Link(BaseModel):
    href: AnyUrl
    title: str | None = None
    rel: str | None = None
    type: str | None = None

    @field_serializer('href')
    def serialize_href(self, href: AnyUrl) -> str:
        return str(href)
```

- `AnyUrl` type validates URLs
- Serializer converts `AnyUrl` object to string for JSON output
- URL validation on input, string on output

**Handling NaN Values** (`types.py:461-475`):

```python
class SnodasZonalStat(BaseModel):
    mean_swe_mm: float | None = None
    # ... other fields

    @field_serializer(
        'mean_swe_mm',
        'mean_depth_mm',
        # ... other fields
        when_used='always',
    )
    def serialize_mean_to_valid_json_value(self, mean: float) -> float | None:
        if isnan(mean):
            return None
        return mean
```

**Why this matters:**

- NaN (Not a Number) is not valid JSON
- Converts NaN to `null` for JSON serialization
- Common with elevation bands that have no data

### 4. Discriminated Unions

**Query Type Discrimination** (`types.py:398-401`):

```python
PourPointQuery = Annotated[
    DateRangeQuery | DOYQuery,
    Field(..., discriminator='type'),
]
```

Used with:

```python
class DateRangeQuery(BaseModel):
    type: Literal['DateRange'] = 'DateRange'
    start_date: date
    end_date: date

class DOYQuery(BaseModel):
    type: Literal['DayOfYear'] = 'DayOfYear'
    month: Month
    day: Day
    start_year: Year
    end_year: Year
```

**What this enables:**

- Single field accepts two different query types
- Pydantic automatically picks correct model based on `type` field
- Type-safe union with discriminator
- Clean API design: one endpoint, multiple query styles

**Example API usage:**

```python
# Date range query
{
    "type": "DateRange",
    "start_date": "20231201",
    "end_date": "20231231"
}

# Day-of-year query (same day across multiple years)
{
    "type": "DayOfYear",
    "month": 4,
    "day": 1,
    "start_year": 2020,
    "end_year": 2023
}
```

### 5. Protocol for Duck Typing

**DateQuery Protocol** (`types.py:283-286`):

```python
from typing import Protocol

class DateQuery(Protocol):
    def stat_query(self: Self, pourpoint_id: int) -> sql.Composed: ...
    def csv_name(self: Self, pourpoint_name: str, zone_size: int = 0) -> str: ...
    def generate_sequence(self: Self) -> Iterator[date]: ...
```

**Why use Protocol:**

- Defines interface both `DateRangeQuery` and `DOYQuery` must implement
- Static type checking without inheritance
- Duck typing: "If it walks like a duck..."
- Both query classes implement these methods differently

**Implementation** (`types.py:294-395`):

```python
class DateRangeQuery(BaseModel):
    # ... fields ...

    def stat_query(self: Self, pourpoint_id: int) -> sql.Composed:
        # SQL query for date range
        return sql.SQL(base_query).format(...)

    def csv_name(self: Self, pourpoint_name: str, zone_size: int = 0) -> str:
        return f'{pourpoint_name}_{self.start_date}-{self.end_date}.csv'

    def generate_sequence(self: Self) -> Iterator[date]:
        # Yields each day in range
        d = self.start_date
        while d <= self.end_date:
            yield d
            d += timedelta(days=1)

class DOYQuery(BaseModel):
    # ... different fields ...

    def stat_query(self: Self, pourpoint_id: int) -> sql.Composed:
        # Different SQL for day-of-year query
        return sql.SQL(base_query).format(...)

    def csv_name(self: Self, pourpoint_name: str, zone_size: int = 0) -> str:
        return f'{pourpoint_name}_{self.month}-{self.day}_{self.start_year}-{self.end_year}.csv'

    def generate_sequence(self: Self) -> Iterator[date]:
        # Yields same day across multiple years
        year = self.start_year
        while year <= self.end_year:
            yield date(year=year, month=self.month, day=self.day)
            year += 1
```

**Benefits:**

- Single code path can handle both query types
- Type checker ensures both implement required methods
- Polymorphism without inheritance

---

## Advanced Pydantic Features

### 1. Config and Settings

```python
from pydantic import BaseModel, ConfigDict

class User(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,  # Strip whitespace from strings
        validate_assignment=True,    # Validate on assignment after creation
        frozen=True,                 # Make immutable
        extra='forbid',              # Forbid extra fields
    )

    name: str
    email: str
```

### 2. Computed Fields

```python
from pydantic import BaseModel, computed_field

class Circle(BaseModel):
    radius: float

    @computed_field
    @property
    def area(self) -> float:
        return 3.14159 * self.radius ** 2

circle = Circle(radius=5)
print(circle.area)  # 78.53975
print(circle.model_dump())  # {'radius': 5.0, 'area': 78.53975}
```

### 3. Generic Models

```python
from typing import Generic, TypeVar
from pydantic import BaseModel

T = TypeVar('T')

class Response(BaseModel, Generic[T]):
    data: T
    message: str

# Use with any type
response = Response[list[int]](
    data=[1, 2, 3],
    message="Success"
)
```

### 4. Validation Context

```python
from pydantic import BaseModel, field_validator, ValidationInfo

class User(BaseModel):
    username: str
    role: str

    @field_validator('username')
    @classmethod
    def validate_username(cls, v: str, info: ValidationInfo) -> str:
        if info.context and info.context.get('admin_mode'):
            return v  # Skip validation in admin mode
        if len(v) < 3:
            raise ValueError('Username too short')
        return v

# Normal validation
user = User(username="ab", role="user")  # ValidationError

# With context
user = User.model_validate(
    {"username": "ab", "role": "admin"},
    context={"admin_mode": True}
)  # OK
```

### 5. JSON Schema Generation

```python
from pydantic import BaseModel

class Product(BaseModel):
    name: str
    price: float
    tags: list[str] = []

print(Product.model_json_schema())
```

Output:

```json
{
  "properties": {
    "name": { "title": "Name", "type": "string" },
    "price": { "title": "Price", "type": "number" },
    "tags": {
      "default": [],
      "items": { "type": "string" },
      "title": "Tags",
      "type": "array"
    }
  },
  "required": ["name", "price"],
  "title": "Product",
  "type": "object"
}
```

This powers OpenAPI/Swagger documentation!

---

## FastAPI vs Django Ninja

### Similarities

Both FastAPI and Django Ninja:

- Use Pydantic for validation
- Generate OpenAPI/Swagger docs
- Support async/await
- Use function-based views with decorators
- Provide type-safe development

### Differences

| Feature                 | FastAPI                 | Django Ninja           |
| ----------------------- | ----------------------- | ---------------------- |
| **Framework**           | Standalone (Starlette)  | Django plugin          |
| **ORM**                 | Any (SQLAlchemy common) | Django ORM (optional)  |
| **Async**               | Native ASGI             | Django's async support |
| **Middleware**          | Starlette middleware    | Django middleware      |
| **Admin**               | None                    | Django Admin           |
| **Auth**                | Custom                  | Django auth system     |
| **Database Migrations** | Alembic (common)        | Django migrations      |
| **Template Engine**     | Jinja2 (optional)       | Django templates       |

### When to Choose FastAPI

- **Greenfield microservices** - No existing Django code
- **Pure API projects** - No admin interface needed
- **High performance requirements** - Needs maximum speed
- **SQLAlchemy preference** - Not using Django ORM
- **Async-first** - Heavy async/await usage

### When to Choose Django Ninja

- **Existing Django projects** - Already using Django
- **Need Django features** - Admin, auth, ORM, middleware
- **Team knows Django** - Familiar with Django patterns
- **Monolithic apps** - Traditional + API in one project
- **FastAPI-like DX in Django** - Want modern API in Django ecosystem

**This project uses Django Ninja** because it appears to be a Django project
that wants:

- Modern API experience (Pydantic + OpenAPI)
- Django ecosystem (middleware, settings, management commands)
- Better performance than DRF
- Type-safe development

---

## Migration and Best Practices

### From Django REST Framework to Pydantic

**DRF Serializer:**

```python
from rest_framework import serializers

class UserSerializer(serializers.Serializer):
    id = serializers.IntegerField()
    email = serializers.EmailField()
    created_at = serializers.DateTimeField()

    def validate_email(self, value):
        if not value.endswith('@example.com'):
            raise serializers.ValidationError("Must be @example.com")
        return value
```

**Pydantic Equivalent:**

```python
from pydantic import BaseModel, EmailStr, field_validator
from datetime import datetime

class User(BaseModel):
    id: int
    email: EmailStr
    created_at: datetime

    @field_validator('email')
    @classmethod
    def validate_email_domain(cls, v: str) -> str:
        if not v.endswith('@example.com'):
            raise ValueError("Must be @example.com")
        return v
```

### Best Practices

1. **Use Type Hints Everywhere**

   ```python
   # Good
   def get_user(user_id: int) -> User:
       return User(id=user_id, ...)

   # Bad
   def get_user(user_id):
       return User(id=user_id, ...)
   ```

2. **Leverage Annotated for Reusable Types**

   ```python
   PositiveInt = Annotated[int, Field(gt=0)]
   EmailStr = Annotated[str, Field(pattern=r'^[^@]+@[^@]+\.[^@]+$')]

   class Product(BaseModel):
       id: PositiveInt
       contact: EmailStr
   ```

3. **Use model_validate for External Data**

   ```python
   # Good - explicit validation
   data = request.json()
   user = User.model_validate(data)

   # Also good - constructor validation
   user = User(**data)
   ```

4. **Separate Request/Response Models**

   ```python
   class UserCreate(BaseModel):
       email: str
       password: str

   class UserResponse(BaseModel):
       id: int
       email: str
       # No password!
   ```

5. **Use Field Aliases for API/DB Differences**

   ```python
   class User(BaseModel):
       user_id: int = Field(alias='id')
       email_address: str = Field(alias='email')

       model_config = ConfigDict(populate_by_name=True)
   ```

---

## Resources

### Official Documentation

- **Pydantic**: https://docs.pydantic.dev/
- **FastAPI**: https://fastapi.tiangolo.com/
- **Django Ninja**: https://django-ninja.rest-framework.com/

### Learning Resources

- Pydantic V2 Migration Guide: https://docs.pydantic.dev/latest/migration/
- FastAPI Tutorial: https://fastapi.tiangolo.com/tutorial/
- Real Python Pydantic Guide: https://realpython.com/python-pydantic/

### This Project's Usage

- `snodas/types.py` - All Pydantic models
- `snodas/views/` - Django Ninja views using these types
- `snodas/urls.py` - API routing with automatic OpenAPI generation

### Key Takeaways

1. **Pydantic = Data Validation Library**
   - Validates data using type hints
   - Standalone library, works anywhere

2. **FastAPI = Web Framework Using Pydantic**
   - Builds APIs with automatic validation
   - Generates OpenAPI docs from Pydantic models

3. **Django Ninja = FastAPI-like Experience in Django**
   - Uses Pydantic like FastAPI
   - Integrates with Django ecosystem
   - This project's choice for modern API + Django features

4. **Type Hints are the Foundation**
   - Enable IDE autocomplete
   - Catch errors before runtime
   - Generate documentation
   - Self-documenting code
