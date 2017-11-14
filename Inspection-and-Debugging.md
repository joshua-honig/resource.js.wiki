resource.js provides a variety of methods and properties to aid inspection and debugging of the resource management process. All of the following members are available on the default [`Context`](https://github.com/joshua-honig/resource.js/wiki/Context) as well as any user-created `Context`:

  - [`debug`](#debug-property)
  - [`is`](#is)
    - [`is.defined`](#isdefined)
    - [`is.resolved`](#isresolved)
  - [`ResourceInfo`](#resourceinfo-class)
  - [`describe`](#describe)
  - [`list`](#list)
    - [`list.all`](#aliased-list-methods)
    - [`list.resources`](#aliased-list-methods)
    - [`list.actions`](#aliased-list-methods)
    - [`list.resolved`](#aliased-list-methods)
    - [`list.unresolved`](#aliased-list-methods)
    - [`list.defined`](#aliased-list-methods)
    - [`list.undefined`](#aliased-list-methods)

## `debug` property

Setting the `resource.debug` property to `true` or `false` will toggle detailed debugging messages logged to the console during the resource definition and resolution process. Some messages, such as a warning when attempting to redefine the same resource ID, are logged to the console even if `resource.debug` is false.

## `is`

The `is` property itself does not do anything, but contains three members for determining the status of certain resources or of the applicable `Context` itself:

### `is.defined`

```typescript
resource.is.defined(resourceID:string):boolean;
```

`is.defined` returns a boolean indicating whether or not the provided resource ID has been defined. A resource is only defined when `define` has been called with the applicable resource ID.

### `is.resolved`

```typescript
resource.is.resolved(resourceID:string):boolean;
```

`is.resolved` returns a boolean indicating whether or not the provided resource ID has been *resolved*. Resolving a literal resource consists of reading the provided literal value, or executing the provided factory function. When resources are resolved depends both on whether it depends on any other resources, and on the value of the `config.immediateResolve` property.

### `is.default`

``` typescript
readonly resource.is.default:boolean;
```

`is.default` is a read-only property indicating whether the applicable context instance is the singleton default context:

#### Example:

```javascript
console.log(resource.is.default); // true
console.log(resource.Context.default.is.default); // true

var context = resource.Context.create('my context');
console.log(context.is.default); // false
```

## `ResourceInfo` class

The [`list`](#list) and [`describe`](#describe) methods documented below return `ResourceInfo` objects. `ResourceInfo` objects provide read-only access to extended information about any resource or pending anonymous action. `ResourceInfo` contains the following properties:

|Property|Type|Description|
|--------|----|-----------|
|id|string|The resource id|
|isDefined|boolean|Whether the resource has been defined by a call to `define`|
|isResolved|boolean|Whether the resource has been resolved|
|isAnonymousAction|boolean|Whether this ResourceInfo represents an anonymous action registered by calling [`require`](https://github.com/joshua-honig/resource.js/wiki/require)|
|isRemote|boolean|Whether this ResourceInfo represents a lazy-loaded resource registered with [`define.remote`](https://github.com/joshua-honig/resource.js/wiki/define#defineremote)|
|definition|any|The factory function or literal value that defines the resource|
|value|any|The resolved value of the resource : Either the literal value provided as the definition, or the result of invoking the factory function provided as the definition|
|dependsOn.resolved|ResourceInfo[]|An array of ResourceInfo objects representing the resolved resources on which the current resource depends|
|dependsOn.unresolved|ResourceInfo[]|An array of ResourceInfo objects representing the unresolved resources on which the current resource depends|
|pendingDependents.actions|ResourceInfo[]|An array of ResourceInfo objects representing the anonymous actions registered with `require`, and which depend on this resource. This will be empty if the resource is resolved|
|pendingDependents.resources|ResourceInfo[]|An array of ResourceInfo objects representing the resources registered with `define`, and which depend on this resource. This will be empty if the resource is resolved|

### `format`

Both individual `ResourceInfo` and the arrays of `ResourceInfo` as returned by the `list` method and its aliases have a `format` method. Calling `format()` on an individual ResourceInfo will return the name, followed by lists of unresolved dependencies or dependent actions and resources, as applicable. Calling `format()` on an array of `ResourceInfo` returned from `list` will return a sorted list of all `ResourceInfo`s in the array, categorized into resolved resources, unresolved resources, undefined resources, and pending actions.
 
## `describe`

`describe` will return a [`ResourceInfo`](#resourceinfo-class) object for the provided resourceID. This will return null for resourceIDs that have not been defined or referenced via another resource or action's list of dependencies.

#### Syntax
```typescript
resource.describe(resourceID:string):ResourceInfo
```

## `list`

`list` will return an array of [`ResourceInfo`](#resourceinfo-class) objects, filtered per the provided arguments. Several filtered aliases are also provided, which are shortcuts for calling `list` with different combinations of arguments.

#### Syntax
```typescript
resource.list(
    includeResources:boolean = true,
    includeActions:boolean = true,
    includeDefined:boolean | undefined = undefined,
    includeResolved:boolean | undefined = undefined,
    includeUrls:boolean = false
):ResourceInfo[];

resource.list.all():ResourceInfo[];
resource.list.resolved():ResourceInfo[];
resource.list.unresolved():ResourceInfo[];
resource.list.defined():ResourceInfo[];
resource.list.undefined():ResourceInfo[];
resource.list.resources():ResourceInfo[];
resource.list.actions():ResourceInfo[];
```
#### Arguments

|Name|Type|Default|Description|
|----|----|-------|-----------|
|includeResources|boolean|true|Whether to include information about named resources, as registered with `define` or referenced via dependency lists|
|includeActions|boolean|true|Whether to include information about actions registered with `require`|
|includeDefined|boolean?|undefined|Whether to filter for defined or undefined resources. If this argument is not provided, both defined and undefined resources will be included|
|includeResolved|boolean?|undefined|Whether to filter for resolved or resolved resources. If this argument is not provided, both resolved and unresolved resources will be included|
|includeUrls|boolean|false|Whether to include information about internal url resources, which represent unique urls referenced via `define.remote`|

#### Aliased `list` Methods

The following table illustrates the equivalent `list` calls for each of the aliased methods:

|Method|Equivalent|Description|
|------|----------|-----------|
|`all`|`list(true, true, null, null, true)`|Return information about all resources, actions, and internal url resources|
|`defined`|`list(true, true, true)`|Return information about all defined resources and actions|
|`undefined`|`list(true, false, false)`|Return information about all undefined resources. A resource exists in the registry but is undefined if its ID has been referenced in a dependency list, but `define` has not been called for the resource|
|`resolved`|`list(true, false, null, true)`|Return information about all resolved resources. Actions are immediately removed when they are executed, so there are no "resolved" actions in the resource.js registry|
|`unresolved`|`list(true, true, null, false)`|Return information about all unresolved resources and actions|
|`actions`|`list(false, true)`|Return information about pending actions registered with `require`. By definition, all returned ResourceInfos will have isDefined = true and isResolved = false.|
|`resources`|`list(true, false)`|Return information about resources defined with `define` or referenced via a dependency list|
