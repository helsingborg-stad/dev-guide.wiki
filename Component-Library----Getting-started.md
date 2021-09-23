# Components

A component consists of three files. A controller **[MyComponent.php]** , a view file[myComponent.blade.php] and a config file[myComponent.json].

## Controller

The controller class extends our BaseController which gives us access to a number of things. For example the classList, attributeList and baseClass.

A boilerplate for a controller with the bare minimum could look like this:

```php
class MyComponent extends \ComponentLibrary\Component\BaseController
{
    public function init() {
      
        //Extract array for easy access (fetch only)
        extract($this->data);
       
    }
}
```

## VIEWS

Each component has at least one view file which is used to render the data from the controller.

These view files are registered within our Blade Engine Wrapper, a headless version of Laravels blade engine.
[Blade Engine Wrapper](https://github.com/helsingborg-stad/dev-guide/wiki/Blade-engine-wrapper)

More information about Blade templates can be found here https://laravel.com/docs/8.x/blade

A simple view could look like this 

```html
<div id="{{ $id }}" class="{{ $class }}" {!! $attribute !!}>
    @if(isset($componentName))
        Hello from {{$componentName}}!
    @endif
</div>
```



## Configuration

Last but not least is the configuration file. We use JSON to specify default values for 
the component properties and the descriptions are used to generate the documentation for our Styleguide
https://github.com/helsingborg-stad/styleguide.

```json

{
    "slug": "myComponent",
    "default": {
        "componentName": false    
    },
    "description": {
       "componentName": "The name of this component"
    },
    "view": "myComponent.blade.php",
    "dependency": {
        "sass": {
            "components": [
               
            ]
        }
    }
}
```
