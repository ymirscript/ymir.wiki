Welcome to the YmirScript guide! This tutorial will cover the main features of YmirScript, a custom language designed for declaring web service routes, authentication, and middleware. We will go through the language's syntax and provide examples to help you understand and utilize YmirScript effectively. This guide assumes you have a basic understanding of REST APIs and JSON.

# Language Basics
YmirScript is a domain-specific language with a concise syntax for declaring web service routes, authentication, and middleware. It supports type checking out of the box and has a simple, easy-to-read structure.

The following is an example of YmirScript code:
```
target JavaScript_ExpressJS;

use json;

use env;

use cors(
	origin: @env.ALLOWED_ORIGIN
);

auth Bearer as apiKey (
    source: header,
    defaultAccess: authenticated
);

auth API-Key as adminKey (
    source: header,
    field: "Admin-Key",
    defaultAccess: public
);

router /api 
    as apiRouter
{
    GET /public?name=string
        as PublicRoute
        authenticate apiKey with ["user"]
        body (
            age: int,
            name: string,
            address: {
                zipCode: int,
                street: string
            }
        )

    POST /admin
        as AdminRoute
        authenticate adminKey with ["admin"]
        body (
            name: string,
            age: int,
            address: {
                zipCode: int,
                street: string
            }
        )

    router /v2
    {
        include "include.ymr"
    }
}

router /another-router
{
    GET /test;
}
```

In the following sections, we will break down the components of YmirScript and explain their usage.

## Target
The `target` keyword is used to specify the target language for the script. It must be placed at the very beginning of the script. For example:
```
target JavaScript_ExpressJS;
```

## Use
The `use` keyword is used to include a module or middleware in the script. You can also pass options to the middleware using parentheses. Some modules, like the env module, expose variables that can be used as values elsewhere in the script.
```
use json;

use env;

use cors(
	origin: @env.ALLOWED_ORIGIN
);
```

## Auth
The `auth` keyword is used to define authentication blocks. You need to specify a source (header, body, or query) and, optionally, a "field" representing the name in the respective source. With "defaultAccess," you can declare the default value for all routes (whether they are accessible without authentication (public) or require authentication (authenticated)).

There can be multiple authentication blocks, but only one can declare "defaultAccess." The optional "as" keyword can be used to name the authentication block.
```
auth Bearer as apiKey (
    source: header,
    defaultAccess: authenticated
);
```

## Routes
Routes are declared using REST methods: GET, DELETE, POST, PUT, PATCH, HEAD, and OPTIONS. They are followed by the route with a leading / and, optionally, query parameters with their required types (YmirScript performs type checking out of the box). The "as" keyword can be used to set a name for the route.

With the "body" and "header" keywords, you can add additional validations. With "authenticate," you can specify a particular authentication block for the route. The optional "with" keyword adds authorization, accepting an array of "roles." Currently supported authentication blocks are "API-Key" and "Bearer." If no alias is set, the type (API-KEY/Bearer) is used as the name.
```
GET /hello?name=string
    as HelloRoute
    body (
        age: int,
        name: string,
        address: {
            zipCode: int,
            street: string
        }
    )
```

## Router
A router represents a group of routes under a general route. It starts with a leading / and the path, followed by optional "authenticate," "header," and "body" keywords. Headers and bodies are merged with child routes for validation purposes.
```
router /api 
    as apiRouter
{
    GET /hello?name=string
        as HelloRoute
        body (
            age: int,
            name: string,
            address: {
                zipCode: int,
                street: string
            }
        )

    POST /person
        as CreatePerson
        body (
            name: string,
            age: int,
            address: {
                zipCode: int,
                street: string
            }
        )

    router /v2
    {
        include "include.ymr"
    }
}

router /another-router
{
    GET /test;
}
```

## Include
The `include` keyword is used to include additional files in your YmirScript. File paths are relative to the working directory.
```
include "include.ymr"
```
## Additions
Additionally, you can use an optional semicolon (;) at the end of route, include, target, and use declarations to improve readability.

# Configuration file - ymir.json
YmirScript allows for an optional configuration file named ymir.json to be placed alongside the main script file in the same directory. This configuration file can contain an object with the following properties:

1. **output**: Specifies the output directory for the compiled files.
1. **debug**: Enables the debug mode for the compiler.
1. **detailedErrors**: Enables experimental detailed error output.
1. **target**: Contains options for specific target plugins.
```json
{
  "output": "./dist",
  "debug": true,
  "detailedErrors": false,
  "target": {
    "option1": "value1",
     "option2": "value2"
  }
}
```

In this example, the compiled files will be output to the dist directory, the debug mode is enabled, and detailed error output is disabled. The target plugin "customTargetPlugin" has been provided with additional options.