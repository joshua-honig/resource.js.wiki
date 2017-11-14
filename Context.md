# Context

All resource.js methods and properties are in fact instance members of a resource `Context`. resource.js automatically creates a single default context, which is also exported as the global variable `resource`. This same default context is exposed as the singleton static property `default` on the `Context` class itself. In addition, resource.js exports the `define` and `require` methods of the default context as global functions:

#### Global exports of default context
|Identifier|Fully Qualified Equivalent|
|----------|--------------------------|
|`resource`|`resource.Context.default`|
|`define`|`resource.Context.default.define` or `resource.define`|
|`require`|`resource.Context.default.require` or `resource.require`|
   
#### User created contexts
In addition to the default context, any number of new, named contexts can be created using `resource.Context.create`. All members on the global `resource` object are also available on any context instance, and all configuration properties are specific to the applicable instance. The only configuration that is shared across all contexts is the current ajax provider (see `ajaxProvider`, `useJQuery`, `useAxios`). 

# Instance members
The instance members of a specific `Context` instance are the same as for the global default context, as documented elsewhere in this wiki.

# Static Properties
The `Context` class itself has a single property `default`, which is the singleton default context (also exported as the global variable `resource`).

# Static methods
The `Context` class itself also has several static methods that can be used to create, retrieve, or destroy new `Context`s. The default context (`resource` itself) cannot be explicitly destroyed, but the same effect can be achieved by calling the `reset()` method on the default context.

## `Context.create`

A new named context can be created with the `Context.create` method. A string name for the context is required. A complete example is provided at the end of this document. Unless the `force` parameter is `true`, attempting to create a named context that already exists with throw an Error. 

```typescript
resource.Context.create(name:string, force:boolean = false):Context;
resource.Context.create(name:string, parentContext:Context, force:boolean = false):Context;
```
### Parameters
|Name|Type|Default|Description|
|----|----|-------|-----------|
|name|string||The case-sensitive name of the context to create|
|force|boolean|false|Whether to overwrite any existing context with the same name|
|parentContext|Context||Parent context (inherits modules defined or resolved in parent context)|

### Parent Context
If a parent context is provided to `Context.create`, the newly created context will maintain a reference to its parent context. Any modules defined in the parent are also available on the child context, but not the other way around. Because the parent context is a subset of the child context, the same module cannot be explicitly defined on both the parent and the child. 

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

### Example
```javascript
// Generated on the server with an injected guid:
const widget_id  = 3023;
const component_guid = '8d5b00b3db9043bd87bb952ccb2f3c29';
const context = resource.Context.create(component_guid, resource);

// Fetch these json blobs in parallel:
context.define.remote('history', '/widget/history/' + widget_id, true);
context.define.remote('relations', '/widget/relations/' + widget_id, true);
context.define.remote('graph', '/widget/graph/' + widget_id, true);

context.require(['history', 'relations', 'graph', 'app-utils', 'jquery', 'app-forms', 'widget-forms'], 
    function(history, relations, graph) {
        let $ = require('jquery');
        let $form = $('#div-' + component_guid);
        let widgetForm = require('app-widget-form');
        new widgetForm($form, component_guid, history, relations, graph);
    }
);

// In widget.dispose:
function dispose() {
    resource.Context.destroy(context);
}
```
 