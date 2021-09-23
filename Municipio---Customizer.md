Municipio is built to be flexible in as many ways as possible. Therefore it provides a set of useful customization tools. 


## Customizer

The customizer is extended in Municipio to easily provide css variable manipulation, add view varaibles and implement modifiers regulated by context in a no-code environment. All you need is a local install, with acf pro enabled to get going. The functionality requires ACF Customizer plugin, which is bundled in the application packages. 

There are three major concepts in the customizer, they are the following:

- View Variables
- Filter (Modifier)
- Css Variable

### Customizer layout
![Customizer overview](https://lucid.app/publicSegments/view/6a24b049-8038-426b-8a1e-ac2f8d1779f5/image.jpeg "Overview of the customizer structure.")

## Adding a panel
The panels are defined by code in the customizerPanels class found in [/library/Customizer/CustomizerPanels.php](https://github.com/helsingborg-stad/Municipio/blob/3.0/develop/library/Customizer/CustomizerPanels.php). This is a multidimensional array that reflects the top and secondary levels. 

````
private $configuration = [
    'component' => [
      [
        'id' => 'card', 
        'title' => "Card", 
        'active' => true
      ]
    ]
]
````

The configuration parameters consists of the following: 
* **id:** A unique id of the panel, this also decides the configuration file to fetch by compiling a name by the standard "customizer-{$id}.json. We will look for this file and utilizate it to prefix, suffix and set default values according to your configuration. 
* **title:** A (for now) untranslatable title to name the panel in the customizer. 
* **active:** If the panel should be visible or not fot the administrator of the site. 

## Creating a new ACF configuration

1. Go to the sections "custom fields".
2. Click add new.
4. Give the setting a suitable name. 
3. Map to the customizer panel using the predefined [location rules](https://www.advancedcustomfields.com/resources/custom-location-rules/) (Customizer == Panel name).
4. Save the panel, the group id will not be persistent before first save of the configuration (group ids can be found just above the publish/update button and looks similar to this: group_6144852296570). 
5. Add to acfExportManager configuration in [/library/Bootstrap.php](https://github.com/helsingborg-stad/Municipio/blob/3.0/develop/library/Bootstrap.php). The key should reflect the customizer-{$id} format described in "adding a panel section". Add the group id as value for the key. 
6. Save the group again to get it stored. 

## Importing a acf configuration


## Creating a customizer option
In this section we assume that you either have creating a new panel or utilizing a previously existing panel. 

1. If you want the field in a new panel, create it according to the "adding a panel" section. 
2. Go to the sections "custom fields".
    * If you have choosen to create a new panel, click add new. Follow up with the "stoing a configuration" documentation. 
    * If you want to add your field to an existing panel, follow the instructions in "importing a acf configuration". 
3. Create your field in decided configuration. 

## Create a css variable

### Colors with transparency

## Create & access a view variable

## Create a filter
A modifier filter can apply classes to all components rendered, they are applied automatically and limited by context arrays. 

### What is a context? 
The context is an array of strings provided whenever a component is used. They are optional and may only exist where needed. We do however encourage the use of context array, to let developers adjust with modifier filters at a granular level. 

We use a dot-based standard for designing context strings. There are not any specification about each level, but we encourage to atleast start with the type of product as a namespace.* Municipio is always in the namespace site. and modularity in the namespace module.*

````
@logotype([
    'src'=> $logotype->url,
    'alt' => $lang->goToHomepage,
    'classList' => ['c-nav__logo'],
    'context' => ['site.header.logo', 'site.header.casual.logo']
])
@endlogotype
```` 
_Example of contexts for the site logoype._

### How do i know what contexts a targeted component are using? 
At the moment the only way to know this, is by browsing trough the code to the view. A backlog item to improve this functionality (visual indicators of contexts in preview). 

# Design share & Design Libray
The design share tab allows you and others to share your design with the community. It was developed because of the phrase "I wan't a site that looks like that!". Now you can, by just selecting the sitename in the dropdown and choosing pushlish. All settings made of the apperance in the customizer, will automatically be transfered to your installation. 

All sites will be automatically published in the design library directory, and there are at this moment no way to opt-out of this feature. The design library will however exclude sites that's not accessible on the internet (DNS lookup feature). 