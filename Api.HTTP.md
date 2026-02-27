https://github.com/xellu/nautica-api/tree/main/nautica/api/http

The HTTP API module provides a simple way to define RESTful endpoints, enforce request requirements, and respond with JSON or error messages.
It wraps FastAPI under the hood while giving type-safe access to request data and integrated validation.

# Features
* Decorator-based route registration for all HTTP methods (`GET`, `POST`, `PUT`, `DELETE`, etc.)
* Auto-generated route paths based on file structure (like SvelteKit)
* Request validation for body, query, headers, form, and cookies using `Require`
* Automatic `RequestContext` creation with validated data
* Convenient response helpers: `Reply`, `ReplyList`, `Error`
* Supports synchronous and asynchronous endpoints


# Usage
To start writing code, firstly create a file in `src/routes/http`, in our case we'll call our file `hello.py`.
- All files in `src/routes/http` will be auto-loaded on start-up
- You can use `src/lib` for shared code

## Importing
```py
from nautica.api.http import (
    Request,
    Require,
    Reply,
    Error,
    Context
)

#or alternatively:
from nautica.api import HTTP
#and refer to everything as HTTP.<something> (e.g. HTTP.Request, HTTP.Reply, etc.)
```

## Creating a Route
```py
from nautica.api.http import Request, Require, Reply, Context

@Request.GET()
async def test(ctx: Context):
    return Reply(hello="world")
```
### Route Naming
Routes are automatically named based on **file path** and **function name**, unless you provide a `name_override`.

For example, if the route above is defined in:
```/src/routes/http/hello.py```
The route will be accessible as:
```/hello/test```
The convention is: `path (relative to src/routes/http)`/`function name (or name_override)`

You can also override the route path manually:
```py
@Request.GET(name_override="hello")
async def test(ctx: Context):
    return Reply(hello="world")
```
This overrides the function name, and the endpoint will be accessible on `/hello/hello`

- You can also create +root.py file, which will ignore the file name part (i.e. if you rename `hello.py` to `+root.py`, the 'hello' func will be acccessible as `/hello`.
> This makes filesystem-based routing predictable and organized, similar to frameworks like **SvelteKit**.

## Request Validation
```py
@Request.GET()
@Require.query(hello=str)
async def greet(ctx: Context):
    hello = ctx.query["hello"] # or ctx.args.query["hello"]
    return Reply(greeting=f"Hello {hello}")
```
* **Require** ensures required keys exist and match their type
* Access validated data through **ctx.args** (or **ctx.body**, **ctx.query**, etc.)
* Built-in fields: **body**, **headers**, **query**, **form**, **cookies**

## Replies
Even though it runs FastAPI under the hood, you can use the Flask's response system (only with dicts and lists)
```py
@Request.GET()
@Require.query(hello=str)
async def greet(ctx: Context):
    hello = ctx.query["hello"]
    if hello != "world":
        return {"error": "Hello isn't world"}, 400
    ...
```
- You can also use Reply helpers, such as `Reply`, `ReplyList` to make the code more readable, and `Error` to standardize error responses
```py
...
return Reply(ok=True)
return ReplyList("Martin", "Alex", "Adam")
return Error("Something went wrong"), 500
```
- But you're not limited to JSON responses, you can use FastAPIs responses if you wish to:
```py
...
from fastapi.responses import PlainTextResponse

@Request.GET()
async def test(ctx: Context):
    return PlainTextResponse("Hello World")
```

# Context Object
`Context`/`RequestContext` class gives access to:
* `ctx.request` - original FastAPI request object
* `ctx.args` - a `RequestContextArgs` object
* * `ctx.args.body` - Request body content
* * `ctx.args.query` - Query parameters in the request URI
* * `ctx.args.cookies` - Request cookies
* * `ctx.args.headers` - Request headers
* * `ctx.args.form` - Request form (requires `python-multiform` library)
* `ctx.body`, `ctx.query`.. - mirror of `ctx.args.<part>`

