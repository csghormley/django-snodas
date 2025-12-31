# Django REST Framework vs Django Ninja

Django REST Framework (DRF) and Django Ninja are both frameworks for building
REST APIs with Django, but they have significantly different approaches and
philosophies.

## Key Similarities

- Both build REST APIs on top of Django
- Both provide serialization/validation
- Both support authentication and permissions
- Both generate API documentation
- Both are production-ready and well-maintained

## Key Differences

### 1. Design Philosophy

**Django REST Framework:**

- Traditional Django approach (class-based views)
- Follows Django's "batteries included" philosophy
- Established in 2011, mature ecosystem

**Django Ninja:**

- Modern Python approach (FastAPI-inspired)
- Emphasizes simplicity and developer experience
- Released in 2020, focuses on modern Python 3.6+ features

### 2. API Definition Style

**DRF - Class-based:**

```python
from rest_framework import viewsets, serializers

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'username', 'email']

class UserViewSet(viewsets.ModelViewSet):
    queryset = User.objects.all()
    serializer_class = UserSerializer
```

**Django Ninja - Function-based with decorators:**

```python
from ninja import NinjaAPI, Schema
from pydantic import BaseModel

class UserSchema(BaseModel):
    id: int
    username: str
    email: str

api = NinjaAPI()

@api.get("/users/", response=list[UserSchema])
def list_users(request):
    return User.objects.all()
```

### 3. Validation & Serialization

**DRF:**

- Uses DRF Serializers (custom framework)
- Manual field definitions
- Tight integration with Django models

**Django Ninja:**

- Uses **Pydantic** models (same as FastAPI)
- Type hints for automatic validation
- More Pythonic, less Django-specific

**Example from this project** - `snodas/types.py`:

```python
from pydantic import BaseModel, Field

class StatsQuery(BaseModel):
    start_date: SnodasDate
    end_date: SnodasDate
    format: OutputFormat = Field(default=OutputFormat.JSON)
```

### 4. Documentation

**DRF:**

- Browsable API (interactive HTML interface)
- Manual schema generation or drf-spectacular
- Requires additional setup for OpenAPI/Swagger

**Django Ninja:**

- **Automatic OpenAPI/Swagger UI** (built-in)
- No extra configuration needed
- Type hints drive documentation

**This project** automatically gets docs at `/api/docs` without extra work.

### 5. Performance

**DRF:**

- Heavier framework with more abstraction layers
- Slightly slower due to class-based architecture

**Django Ninja:**

- **~2-3x faster** than DRF (benchmarks)
- Lightweight, less overhead
- Better for high-throughput APIs

### 6. Async Support

**DRF:**

- Limited async support
- Mostly synchronous

**Django Ninja:**

- **First-class async support**
- Can mix sync and async views easily:

```python
@api.get("/sync")
def sync_view(request):
    return {"type": "sync"}

@api.get("/async")
async def async_view(request):
    data = await fetch_data()
    return {"type": "async", "data": data}
```

### 7. Code Verbosity

**DRF** - More verbose but explicit:

```python
class PourPointSerializer(serializers.Serializer):
    pourpoint_id = serializers.IntegerField()
    name = serializers.CharField()
    station_triplet = serializers.CharField()
    area_meters = serializers.FloatField(required=False)

    def validate_area_meters(self, value):
        if value < 0:
            raise serializers.ValidationError("Area must be positive")
        return value
```

**Django Ninja** - More concise:

```python
class PourPoint(BaseModel):
    pourpoint_id: int
    name: str
    station_triplet: str
    area_meters: float | None = None

    @validator('area_meters')
    def area_must_be_positive(cls, v):
        if v is not None and v < 0:
            raise ValueError('Area must be positive')
        return v
```

### 8. Learning Curve

**DRF:**

- Steeper learning curve
- Need to understand serializers, viewsets, routers, permissions
- More concepts to learn

**Django Ninja:**

- **Easier for beginners**
- Familiar to FastAPI users
- Type hints make code self-documenting

### 9. Example from This Project

This project uses Django Ninja in `snodas/views/stats.py`:

```python
@api.get(
    '/pourpoints/{pourpoint_id}/stats/date-range',
    response={200: types.StatsDateRange, 404: types.Error},
)
def get_pourpoint_stats(
    request,
    pourpoint_id: int,
    query: types.StatsQueryDateRange = Query(...),
):
    # Function-based, type-hinted, clean
    return stats.get_date_range(pourpoint_id, query)
```

The equivalent in DRF would require:

- A ViewSet or APIView class
- A separate Serializer class
- Manual URL routing
- More boilerplate code

## When to Use Each

### Choose **Django REST Framework** if:

- You have an existing DRF codebase
- You need the browsable API interface
- You want access to the vast DRF ecosystem (plugins, tutorials)
- Your team is comfortable with class-based views
- You need Django ORM-tight integration features

### Choose **Django Ninja** if:

- Starting a new API project
- You want FastAPI-like developer experience
- You prefer function-based views and type hints
- You need better performance
- You want automatic OpenAPI documentation
- You're comfortable with Pydantic
- You want async support

## Summary Table

| Feature            | Django REST Framework  | Django Ninja         |
| ------------------ | ---------------------- | -------------------- |
| **Style**          | Class-based            | Function-based       |
| **Validation**     | DRF Serializers        | Pydantic             |
| **Documentation**  | Manual/drf-spectacular | Auto OpenAPI/Swagger |
| **Performance**    | Good                   | Better (2-3x faster) |
| **Async**          | Limited                | First-class          |
| **Learning Curve** | Steeper                | Gentler              |
| **Ecosystem**      | Massive                | Growing              |
| **Boilerplate**    | More                   | Less                 |
| **Released**       | 2011                   | 2020                 |
| **Type Safety**    | Manual                 | Built-in             |

## Why This Project Uses Django Ninja

Looking at this codebase, Django Ninja was likely chosen because:

1. **Type Safety**: Heavy use of Pydantic models in `snodas/types.py`
2. **Modern Python**: The project uses Python 3.12+ features
3. **Performance**: Geospatial queries can be heavy, Ninja adds less overhead
4. **Simplicity**: The views are clean function-based code
5. **Auto Documentation**: `/api/docs` provides instant Swagger UI
6. **Raw SQL Queries**: No Django ORM means less benefit from DRF's model
   integration

## Django Ninja in This Project

### API Structure

The API is defined in `snodas/urls.py`:

```python
from ninja import NinjaAPI

api = NinjaAPI()

# Register route modules
api.add_router('/pourpoints/', pourpoints_router)
api.add_router('/tiles/', tiles_router)
```

### Type Definitions

All request/response types are centralized in `snodas/types.py`:

```python
from pydantic import BaseModel
from typing import Literal

class SnodasDate(BaseModel):
    """Custom type for SNODAS date format (YYYYMMDD)"""
    ...

class StatsQueryDateRange(BaseModel):
    start_date: SnodasDate
    end_date: SnodasDate
    format: Literal['json', 'csv'] = 'json'
```

### View Implementation

Views are simple functions in `snodas/views/`:

```python
from ninja import Router
from snodas import types

router = Router()

@router.get('/{pourpoint_id}/', response=types.PourPoint)
def get_point(request, pourpoint_id: int):
    return pourpoints.get_point(pourpoint_id)
```

### Content Negotiation

The API supports multiple output formats:

```python
@router.get('/stats/', response={200: types.Stats})
def get_stats(request, query: types.StatsQuery = Query(...)):
    if query.format == 'csv':
        return HttpResponse(
            generate_csv(data),
            content_type='text/csv'
        )
    return data  # JSON by default
```

## Resources

- **Django Ninja Documentation**: https://django-ninja.rest-framework.com/
- **Django REST Framework Documentation**:
  https://www.django-rest-framework.org/
- **Pydantic Documentation**: https://docs.pydantic.dev/
- **FastAPI Documentation**: https://fastapi.tiangolo.com/ (similar API to
  Ninja)

## Migration Notes

If you ever need to migrate between frameworks:

### From DRF to Ninja:

1. Convert Serializers to Pydantic models
2. Convert ViewSets to function-based views with decorators
3. Replace DRF routers with Ninja routers
4. Update authentication/permission decorators

### From Ninja to DRF:

1. Convert Pydantic models to DRF Serializers
2. Convert function views to ViewSets or APIViews
3. Set up DRF routers
4. Configure authentication classes

Both frameworks are excellent choices - DRF is the "traditional" option with
huge community support, while Django Ninja is the "modern" option that brings
FastAPI's developer experience to Django.
