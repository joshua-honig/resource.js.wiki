# Context

The resource.js dependency handling methods (`define`, `require`, etc) and configuration properties are always associated with a specific instance of a resource.js `Context`. For convenience, the globally exported variable `resource` is also a reference to a default context. In addition, the globally exported functions `define` and `require` are in fact bound to the instance `define` and `require` methods of the default context.

In addition to the default context, any number of new, named contexts can be created using `resource.Context.create`. All members on the global `resource` object are also available on any context instance, and all configuration properties are specific to the applicable instance. The only configuration that is shared across all contexts is the current ajax provider (see `ajaxProvider`, `useJQuery`, `useAxios`). 

# Instance members
The instance members of a specific `Context` instance are the same as for the global default context, as documented elsewhere in this wiki.

# Static methods
The `Context` class itself also has several static methods that can be used to create, retrieve, or destroy new `Context`s. The default context (`resource` itself) cannot be explicitly destroyed, but the same effect can be achieved by calling the `reset()` method on the default context.

## `Context.create`

A new named context can be created with the `Context.create` method. A string name for the context is required. A complete example is provided at the end of this document. Unless the `force` parameter is `true`, attempting to create a named context that already exists with throw an Error. 

```typescript
resource.Context.create(name:string, force:boolean = false):Context;
```
### Parameters
|Name|Type|Default|Description|
|----|----|-------|-----------|
|name|string||The case-sensitive name of the context to create|
|force|boolean|false|Whether to overwrite any existing context with the same name|

 
## `Context.get`

A previously created context can be retrieved by name, and optionally created if it does not yet exist. A complete example is provided at the end of this document. 

```typescript
resource.Context.get(name:string, create:boolean = false):Context;
```

### Parameters

|Name|Type|Default|Description|
|----|----|-------|-----------|
|name|string||The case-sensitive name of the context to retrieve|
|create|boolean|false|Whether to create the context if it does not exist|

## `Context.destroy`

Destroy a named context. A complete example is provided at the end of this document. Although a Context object can be provided in place of a name, resource.js will not destroy the default context even if it is provided (`resource.Context.destroy(resource)`). To clear the default context, use the `reset` method.

```typescript
resource.Context.destroy(name:string, recursive:boolean = true, strict:boolean = false):void;
resource.Context.destroy(context:Context, recursive:boolean = true):void;
```

### Parameters

|Name|Type|Default|Description|
|----|----|-------|-----------|
|name|string||The case-sensitive name of the context to retrieve|
|context|Context||A Context object to destroy. Attempting to destroy the default context will throw an Error|
|recursive|boolean|true|Whether to call destroy() on each of the context's defined resources|
|strict|boolean|false|Whether to throw an error if the specified named context does not exist| 
 
## Example

The example provided in the `destroy` method can be reworked more cleanly with a named context:

