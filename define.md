# `define`
Use `define` to associate a string identifier to a resource. Resources can be anything.

> resource.js operates within one or more `Context`s. The globally exported variable `resource` is also a reference to the current default context. The global function `define` is an alias for the `define` method on the current default context. Thus `define` is an alias for `window.resource.define`, but `define` can also be called on any `Context` instance.

## Contents

 - [`define`](#define) : Basic usage similar to AMD loaders
 - [`define.external`](#defineexternal) : Add externally defined resources 
 - [`define.remote`](#defineremote) : Declare urls for lazy-loaded resources

## `define`

#### Syntax
```typescript
define(resourceID:string, factory:Function):void
define(resourceID:string, dependencies:string[], factory:Function):void
define(resourceID:string, value:any):void
define(resourceID:string, value:Function, isLiteral:boolean):void
```

### JavaScript modules via factory functions 
JavaScript modules can be defined with factory functions using the same syntax as AMD loaders, with the exception that the module id is **required** and named dependencies will be treated as literal identifiers, not paths:
   
```javascript
// typical factory function definition with no dependencies
define('string-utils', function() { 
    return { pad: function(str, width, padChar) { ... } } 
});

// typical factory function with dependencies
define('app-user-form', ['jquery', 'app-constants', 'app-form-base'], function($, constants, FormBase) {
    function UserForm() { ... }
    return UserForm;
});
```

### Literal values
Unlike AMD loaders, resources can be anything. No plugins or special syntax is required. A literal function can also be defined as a resource (not treated as a factory function) if no depenencies are specified, and the third argument is `true`.

```javascript
// defining a resource that is a literal object
define('setup-data', { ... json blob ... });

// defining a resource that is a function itself (not a factory function)
define('cool-func', function() { ... }, true);
```

## `define.external`

define.external allows you to register an external library as a named resource even if you're not sure when that library will be loaded. resource.js will keep checking at regular intervals until the resource is available. The interval and timeout of these checks is configurable, but defaults to every 100ms for a maximum of 10 seconds.

#### Syntax
```typescript
define.external(resourceID:string):void
define.external(resourceID:string, string:variableName):void
define.external(resourceID:string, source:Function):void
define.external(resourceID:string, source:Function, test:Function):void
```

### Expecting a global variable
In the simplest case, you know a library will register a global variable:

```javascript
// This works, but requires you to know that moment is already loaded:
define('moment', moment, true);

// This will automatically keep checking for moment until it is defined:
define.external('moment');

// This will do the same for jQuery. resource.js will check for the global variable 'jQuery'
// (capital 'Q') but will register it as 'jquery' within the resource.js dependency registry
define.external('jquery', 'jQuery');
```

### Evaluating an arbitrary expression
You can also provide a source function. resource.js will keep invoking the source function until it successfully returns a non-null value. Errors will be silently swallowed. Alternatively, a separate test function can be provided, and resource.js will keep checking until `test` returns `true`, and then will invoke `source` to actually get the resource.

```javascript
// I know that when jQuery datatables is loaded, then window.jQuery.fn.dataTable will exist
define.external('jquery-datatables', function() { return window.jQuery.fn.dataTable });

// When some weird side effect has occurred, I know the library is loaded, and / or
// I don't like throwing and swallowing a bunch of errors
define.external(
  'ui-monitor', 
  function() { return window.__secretName.instance(); },
  function() { return document.getElementById('__UI_MONITOR') != null; }
};
```

## `define.remote`

define.remote allows you to declare a url from which a named resource should be loaded when it is required. Multiple resources can be associated with the same url, accommodating bundled scripts. The default usage assumes that the target url is a script file which, when executed, will itself call `define` to concretely define the applicable resources. Alternatively, you can indicate that the url represents a literal content resource (json, html, etc). 

**Note:** the order in which `define.remote` and `define` is called doesn't matter. The only requirement is that `define` and `define.remote` can only be called once each for the same resourceID.

#### Syntax
```typescript
define.remote(resourceID:string, url:string):void
define.remote(resourceIDs:string[], url:string):void 
define.remote(resourceID:string, url:string, isLiteral:boolean):void
```

### Declaring the location of a module
As noted above, resource.js makes a different decision than conformant AMD module loaders when it comes to file paths and lazy loading. In AMD loaders, dependency strings are treated as paths relative to the file in which `require` or `define` is called. This gives you path-based lazy-loading of script files for free, but requires that all of your modules know where they are on disk relative to each other, and also precludes bundling unless you introduce a transpiling JavaScript build step. 

resource.js makes no assumptions about the file structure of your modules or other resources. The cost of this is that lazy loading requires you to explicitly declare the location of resources. In practice, all of these declarations can go in a single manifest script. Further, you will generally have one version of the manifest script for dev, where most script modules are in their own files, and another for prod, where script modules are consolidated into a small number of bundle files.

```javascript
// In manifest-dev.js:
define.remote('app-user-form', '/js/admin/app-user-form.js');
define.remote('app-roles-form', '/js/admin/app-roles-form.js');
define.remote('app-group-form', '/js/admin/app-group-form.js');
define.remote('app-user-audit', '/js/admin/app-user-form.js');

// In manifest-prod.js
// It's ok to use the same url for multiple resources
const adminBundleUrl = '/dist/js/adminForms.js';
define.remote('app-user-form', adminBundleUrl);
define.remote('app-roles-form', adminBundleUrl);
define.remote('app-group-form', adminBundleUrl);
define.remote('app-user-audit', adminBundleUrl);

// ... But it's more convenient to use array syntax for this
define.remote(['app-user-form', 'app-roles-form', 'app-group-form', 'app-user-audit'], adminBundleUrl);
```

### Declaring content resources
define.remote can also be used to succinctly define content resources. This is useful for declaring expensive or dynamic data that only needs to be loaded in certain situations (such as going to a certain route in a single page application), and simplifies the logic for fetching such resources compared to more complex chains of `Promises`s or other callback strategies.

```javascript
// Compiled data blobs for building walkthrough
define.remote('asset-hq-building', '/models/compiledAsset?modelId=hq-building', true);
define.remote('asset-hq-hvac', '/models/compiledAsset?modelId=hq-hvac', true);
define.remote('asset-hq-wan', '/models/compiledAsset?modelId=hq-wan', true);
 
// If user loads the building viewer, load the assets
function openBuildingViewer(mode) {
    ... /* other stuff */
    viewer.init();
    require('asset-hq-building', function(asset) { viewer.load(asset) }); 
    
    switch(mode) {
        case 'hvac':
            require('asset-hq-hvac', function(asset) { viewer.load(asset) }); 
            break;
            
        case 'wan':
            require('asset-hq-wan', function(asset) { viewer.load(asset) }); 
            break;
    }
}
```