# Styleguide



## Documentation

The styleguide is the home our component documentation.

Each component is categorized after a so called Atomic design.
Meaning a component be either a Atom, Molecule or Organizm.

### Atoms are the fundamental building blocks. 

They are rarely used just by them self but mostly used to build more advanced components.

### Molecules are the next level in the Atomic Design System. 

These are components that bring funtionality and interactive elements to your pages.

### Organisms are groups of molecules joined together.
They form a relatively complex, distinct section of an interface.

 
## How to document a component

### The starting point 
After a new component has been created you start by creating a new file under views/pages/components/{Atomic denotation}/{ComponentName}.

For example say you want to create a text component. 

This would be an Atom because it will probably be used by Molecules and they in turn

included in Organizms. So the path would be views/pages/components/Atoms/Text.blade.php.

1. Create a new documentation view `touch views/pages/components/{Atomic denotation}/{ComponentName}.blade.php`

```php
@extends('layout.containers.doc')

@section('doc-content')
    @markdown
        #A title      
    @endmarkdown


    @doc(['slug' => '{ComponentNamess}'])
    @enddoc
@stop
```

2. Create a new component usage directory `mkdir views/pages/usage/{ComponentName}` 
3. Create a usage example view `touch views/pages/usage/{ComponentName}/{ExampleName}.blade.php` 

```php
@text(['key' => 'value'])
@endtext
```

4. Create a configuration file for the usage examples `touch views/pages/usage/{ComponentName}/{ExampleName}.json` 
```php
{
    "ExampleName":{
        "heading": "A heading",
        "subHeading": "",
        "text": "An explanation of the example."
    }
}
```

## Utility classes

Utility classes are 

