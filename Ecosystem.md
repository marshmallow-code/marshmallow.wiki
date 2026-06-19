**A list of a few marshmallow-related repositories. Please don't hesitate to add yours here.**

## Data Classes

- [lidatong/dataclasses-json](https://github.com/lidatong/dataclasses-json) - Autogenerate marshmallow schemas for Python [dataclasses](https://docs.python.org/3/library/dataclasses.html)
- [python-desert/desert](https://github.com/python-desert/desert) - Serialization for dataclasses and attrs classes
- [lovasoa/marshmallow-dataclass](https://github.com/lovasoa/marshmallow_dataclass) - Automatic generation of marshmallow schemas from dataclasses
- [smarie/marshmallow-pyfields](https://smarie.github.io/python-marshmallow-pyfields/) - Automatic generation of marshmallow schemas from [`pyfields`](https://smarie.github.io/python-pyfields/) classes

## Factory Pattern

- [devinaconley/py-object-factory](https://github.com/devinaconley/py-object-factory) - factory pattern for object creation, serialization, and polymorphism


## Fields and Custom Schemas

- ~~[justanr/marshmallow_enum](https://github.com/justanr/marshmallow_enum) - Enum field~~ deprecated as [enums are now supported by Marshmallow 3.18.0](https://github.com/justanr/marshmallow_enum/issues/51)
- [marshmallow-polyfield](https://github.com/Bachmann1234/marshmallow-polyfield) - Polymorphic field
- [marshmallow-code/marshmallow-oneofschema](https://github.com/marshmallow-code/marshmallow-oneofschema) - Multiplexes other schemas based on object type
- [daniil-berg/marshmallow-generic](https://github.com/daniil-berg/marshmallow-generic) - Generic schema with full typing support and minimal boilerplate
- [justanr/marshmallow-annotations](https://github.com/justanr/marshmallow-annotations) - Generate schemas from type annotations
- [facultyai/marshmallow-dataframe](https://github.com/facultyai/marshmallow-dataframe) - Generate schemas for Pandas DataFrames
- [adamboche/python-marshmallow-union](https://github.com/adamboche/python-marshmallow-union) - Union fields
- [and-semakin/marshmallow-toplevel](https://github.com/and-semakin/marshmallow-toplevel) - Load & validate top-level lists
- [szymansd/marshmallow-always-list-field](https://github.com/szymansd/marshmallow-always-list-field) - Converts field values to list


## Forms

- [podhmo/marshmallow-form](https://github.com/podhmo/marshmallow-form)

## Framework Integration

- [marshmallow-code/flask-marshmallow](https://github.com/marshmallow-code/flask-marshmallow) - Flask integration
- [marshmallow-code/flask-smorest](https://github.com/marshmallow-code/flask-smorest) - DB agnostic framework to build auto-documented REST APIs with Flask and marshmallow 
- [marshmallow-code/django-rest-marshmallow](https://github.com/marshmallow-code/django-rest-marshmallow) - Integration with Django REST Framework
- [apiflask/apiflask](https://github.com/apiflask/apiflask) - Lightweight Python web API framework based on Flask and marshmallow-code projects
- [hug](https://github.com/timothycrosley/hug) - hug has built-in support for marshmallow schemas and types. Simply pass in the marshmallow object as a type annotation and hug will enforce it.
- [4Catalyzer/flask-resty](https://github.com/4Catalyzer/flask-resty) - Building blocks for REST APIs for Flask.
- [morepath/more.marshmallow](https://github.com/morepath/more.marshmallow) - marshmallow schema (de)serialization for Morepath
- [miLibris/flask-rest-jsonapi](https://github.com/miLibris/flask-rest-jsonapi) - Flask extension to build REST APIs around JSONAPI 1.0 specification. Relies on [marshmallow-jsonapi](https://github.com/marshmallow-code/marshmallow-jsonapi) for serialization
- [plangrid/flask-rebar](https://github.com/plangrid/flask-rebar) - Flask extension that uses marshmallow for validation/marshaling and autogenerates Swagger/documentation.
- [Nobatek/flask-rest-api](https://github.com/Nobatek/flask-rest-api) - REST API framework built upon marshmallow, webargs, and apispec.
- [ergo/pyramid_apispec](https://github.com/ergo/pyramid_apispec) - Validate Pyramid REST API's with marshmallow and generate OpenAPI documentation from the schemas.
- [flask-pro/flask-first](https://github.com/flask-pro/flask-first) - Flask extension for using "specification first" principle via OpenAPI specification. Automatically generating Marshmallow schemas to validate and serialize a request from OpenAPI schemas.

## ORM Integration

- [marshmallow-code/marshmallow-sqlalchemy](https://github.com/marshmallow-code/marshmallow-sqlalchemy) - SQLAlchemy integration
- [touilleMan/marshmallow-mongoengine](https://github.com/touilleMan/marshmallow-mongoengine) - MongoEngine integration
- [klen/marshmallow-peewee](https://github.com/klen/marshmallow-peewee) - Peewee integration
- [Scille/umongo](https://github.com/Scille/umongo) - Async/Sync MongoDB ODM based on Marshmallow

## HTTP APIs

- [marshmallow-code/marshmallow-jsonapi](https://github.com/marshmallow-code/marshmallow-jsonapi/) - JSON API 1.0 formatting
- [marshmallow-code/apispec](https://github.com/marshmallow-code/apispec) - Pluggable Swagger spec generator with an extension for marshmallow
- [marshmallow-code/webargs](https://github.com/marshmallow-code/webargs) - Request argument parsing built on top of marshmallow
- [podhmo/swagger-marshmallow-codegen](https://github.com/podhmo/swagger-marshmallow-codegen) - Generate marshmallow Schemas from swagger definition files
- [prkumar/uplink](https://github.com/prkumar/uplink) - uplink has [built-in support for marshmallow](https://github.com/prkumar/uplink/tree/master/examples/marshmallow); set your schema as a method's return type, then uplink will automatically deserialize the response.

## JSON Schema

- [fuhrysteve/marshmallow-jsonschema](https://github.com/fuhrysteve/marshmallow-jsonschema) - Translates marshmallow schemas into JSON Schema Draft v7 compliant JSON Schema.

## Performance

  - [AstekGroup/pulse-marshmallow](https://github.com/AstekGroup/pulse-marshmallow) - Optional Rust/PyO3 accelerator for `Schema.dump`/`load` — drop-in `Schema` subclass with pure-Python fallback

## Recipes

- [Dowwie/marshmallow_recipes](https://github.com/Dowwie/marshmallow_recipes) - Useful recipes

## Utilities

- [sloria/environs](https://github.com/sloria/environs) - Parses environment variables.

## Validation

- [marshmallow-code/marshmallow-validators](https://github.com/marshmallow-code/marshmallow-validators) - Use 3rd-party validators (e.g. WTForms, colander) validators with marshmallow