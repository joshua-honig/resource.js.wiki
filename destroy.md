# `destroy`

`resource.destroy` removes the provided resource id from the resource.js registry, and will invoke a [destructor method](#resource-destructor) if it finds one. This does not guarantee the resource can be garbage collected, nor does it "undefine" the value of the resource already injected into other resource definitions. This is most useful when cleaning up strongly-named resources associated with a chunk of a single page application or other long-lived page.

Alternatively, you can create and destroy an entire named [`Context`](https://github.com/joshua-honig/resource.js/wiki/Context).

#### Syntax

```TypeScript
resource.destroy(resourceID:string):void
```

### Example
```javascript
// Generated on the server with an injected guid:
const widget_id  = 3023;
const component_guid = '8d5b00b3db9043bd87bb952ccb2f3c29';
const history_rsrc = 'widget-history-' + component_guid;
const relations_rsrc = 'widget-relations-' + component_guid;
const graph_rsrc = 'widghet-graph-' + component_guid;

// Fetch these json blobs in parallel:
define.remote(history_rsrc, '/widget/history/' + widget_id, true);
define.remote(relations_rsrc, '/widget/relations/' + widget_id, true);
define.remote(graph_rsrc, '/widget/graph/' + widget_id, true);

require([history_rsrc, relations_rsrc, graph_rsrc, 'app-utils', 'jquery', 'app-forms', 'widget-forms'], 
    function(history, relations, graph) {
        let $ = require('jquery');
        let $form = $('#div-' + component_guid);
        let widgetForm = require('app-widget-form');
        new widgetForm($form, component_guid, history, relations, graph);
    }
);

// In widget.dispose:
function dispose() {
    resource.destroy('widget-history-' + this.guid);
    resource.destroy('widget-relations-' + this.guid);
    resource.destroy('widget-graph-' + this.guid);
}
```
 
### Resource destructor

When invoking `destroy` on a resource, resource.js will check if the resource value has a member called `~` (tilde) that is a function. If so, the resource.js will attempt to invoke that method on the resource value without any arguments. This is the equivalent to the following:

```javascript
let value = resource.get('resource-id')
if(value != null && ('function' == typeof value['~'])) {
    try {
        value[~]();
    } catch { /* ignore */ }
}
```
