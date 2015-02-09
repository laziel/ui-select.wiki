The `ui-select` directive is the main directive of the module.

### Attributes

| option | description | value |
|---|---|---|
| `close-on-select` | Closes a multi-select upon selection | boolean |
| `ng-disabled` | Control is disabled | boolean |
| `ng-model` | Object bound to control | string,number,array |
| `search-enabled` | Search is enabled | boolean |
| `refresh` | Define the source of data as an $http request. ui-select will call this function as dictated by the `refresh-delay` setting | string ($scope function) |
| `refresh-delay` | If the `refresh` attribute is present, the default delay is set to `1000`.  Override this by setting a millisecond value via `refresh-delay` | integer |
| `reset-search-input` | Clears the search box after selecting an option | boolean |
| `theme` | Style of control, see themes section | string |
| `tagging` | Enable tagging mode (add new items on the fly). Accepts a string which is a scope function. If your model is an array of objects, this string is **required**. The function will be passed the new item as a string and should return an object which is the transformed value to be pushed to the items array. | string ($scope function)|
| `tagging-label` | Set a label for tags that appear in the dropdown. Expects a string or `false`.  If `false`, then tagging happens without new items appearing in the dropdown. If empty or undeclared, `tagging-label` defaults to `(new)` | string, boolean |
| `tagging-tokens` | Specify keyboard keys that will trigger creation of a new tag. Multiple keys can be separated by a pipe `|`, `SPACE` is declaration for literal spacebar. (Defaults to `ENTER` and `,`) | string |

### Events

| event name | description | example |
|---|---|---|
| `on-remove` | Occurs when an item was removed | `on-remove="someFunction($item, $model)"` |
| `on-select` | Occurs when an item was selected | `on-select="someFunction($item, $model)"` |
| `on-select` | Occurs when an select has closed | `on-close="someFunction()"` |

### Global Config Options

You can set some options at the global level using the `uiSelectConfig` constant like:

    app.config(function(uiSelectConfig) {
      uiSelectConfig.theme = 'bootstrap';
      uiSelectConfig.resetSearchInput = true;
    });

### Themes

ui-select has the following themes:

- `bootstrap` inspired from the popular [bootstrap framework](http://getbootstrap.com/).
- `select2` inspired from [select2](http://ivaynberg.github.io/select2/) jQuery widget
- `selectize` inspired from [selectize](http://brianreavis.github.io/selectize.js/) jQuery widget

Themes can be set at a global level using a provider:

    var app = angular.module('app', ['ui.select']);

    app.config(function(uiSelectConfig) {
      uiSelectConfig.theme = 'bootstrap';
    });
    
or as a property on the select element like:

    <ui-select ng-model="animal.id" theme="bootstrap">
        ...
    </ui-select>

#### Themes: Bootstrap

If you already use Bootstrap, this theme will save you a lot of CSS code compared to the Select2 and Selectize themes.

Bower:
- `bower install bootstrap`
- `<link rel="stylesheet" href="bower_components/bootstrap/dist/css/bootstrap.css">`
- Or the [LESS](http://lesscss.org/) version: `@import "bower_components/bootstrap/less/bootstrap.less";`

[Bootstrap CDN](http://www.bootstrapcdn.com/):
- `<link rel="stylesheet" href="http://netdna.bootstrapcdn.com/bootstrap/3.1.1/css/bootstrap.css">`

Configuration:
```JavaScript
app.config(function(uiSelectConfig) {
  uiSelectConfig.theme = 'bootstrap';
});
```

#### Themes: Select2

Bower:
- `bower install select2#~3.4.5`
- `<link rel="stylesheet" href="bower_components/select2/select2.css">`

[cdnjs](http://cdnjs.com/):
- `<link rel="stylesheet" href="http://cdnjs.cloudflare.com/ajax/libs/select2/3.4.5/select2.css">`

Configuration:
```JavaScript
app.config(function(uiSelectConfig) {
  uiSelectConfig.theme = 'select2';
});
```

#### Themes: Selectize

Bower:
- `bower install selectize#~0.8.5`
- `<link rel="stylesheet" href="bower_components/selectize/dist/css/selectize.default.css">`
- Or the [LESS](http://lesscss.org/) version: `@import "bower_components/selectize/dist/less/selectize.default.less";`

[cdnjs](http://cdnjs.com/):
- `<link rel="stylesheet" href="http://cdnjs.cloudflare.com/ajax/libs/selectize.js/0.8.5/css/selectize.default.css">`

Configuration:
```JavaScript
app.config(function(uiSelectConfig) {
  uiSelectConfig.theme = 'selectize';
});
```
    
### Examples: Multiple Selection

Multi selection allows the user to select multiple values.  To enable it add the the `multiple` attribute to your select element; example:

     <ui-select multiple ng-model="animal.id">
        ...
     </ui-select>
     
in the `ui-select-match` element you need to change your naming to match your selected item like:

    <ui-select-match placeholder="Select person...">
        {{$item.name}} &lt;{{$item.email}}&gt;
    </ui-select-match>

note the `$item` usage instead of `$select.selected.name` like in a our single item implementation.

###### Multi-select with complex objects

If you wish to do multi-selection with complex object types, you can use the `track-by` expression to define the primary key.  Example:

	model.selected = { 
		name: 'Samantha',  
		email: 'something different than array source',  
		group: 'bar', 
		age: 30 
	};

with the following ui-select markup:

	<ui-select ng-model="model.selected">
		<ui-select-match placeholder="Pick one...">{{$select.selected.name}}</ui-select-match>
		<ui-select-choices repeat="person in people | filter: $select.search track by person.name">
			<div ng-bind-html="person.name | highlight: $select.search"></div>
			<div ng-bind-html="person.email | highlight: $select.search"></div>
		</ui-select-choices>
	</ui-select>'

For more information, see [the PR](https://github.com/angular-ui/ui-select/pull/256).


### Examples: Tagging

###### Simple String Tags with Custom Tag Label

    <ui-select multiple tagging tagging-label="(custom 'new' label)" ng-model="multipleDemo.colors">
	<ui-select-match placeholder="Select colors...">{{$item}}</ui-select-match>
	<ui-select-choices repeat="color in availableColors | filter:$select.search">
	    {{color}}
	</ui-select-choices>
    </ui-select>

### Examples: Async

     <ui-select-choices repeat="address in addresses track by $index"
             refresh="refreshAddresses($select.search)"
             refresh-delay="0">