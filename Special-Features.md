# VaadinBuilder Features Not Directly Derived From Vaadin Classes

## Component Key
VaadinBuilder internally stores all created components in a map.
Their keys are set with the property uikey in the property map. 
If no uikey is given, it will be automatically generated from component type and a
sequential number (e.g. label1, label2, …). 
Keys can get a prefix to easily distinguish between similar components in different UI areas (i.e. different tab pages).

The method `getUiComponents()` gives access to the map of all components created
with a VaadinBuilder. So each component can be referenced with its uikey.

## Subtree Element
The subtree element supports building separate parts of a Vaadin UI in separate files.

## Setting Component Alignment and Grip-Position
In Vaadin, component alignment in its containing parent container and its cell position in a Grid container are defined when adding it to the container. That is a different approach than in most UI toolkits. Using VaadinBuilder, you assign alignment and grid position to the child component. It is then automatically propagated to the parent container when actually building the component tree.

## Adding Additional Components
To add additional components to the VaadinBuilder, use the methods
* [`addCustomContainer(String name, String fqn)`](https://geobe.github.io/vaadin-builder-doc/de/geobe/util/vaadin/builder/VaadinBuilder.html#addCustomContainer(java.lang.String,%20java.lang.String))
* [`addCustomField(String name, String fqn)`](https://geobe.github.io/vaadin-builder-doc/de/geobe/util/vaadin/builder/VaadinBuilder.html#addCustomField(java.lang.String,%20java.lang.String))

for adding container and field components. Then your components can be used like all built-in components for UI tree generation. All component properties with `setXxx(...)` or `addXxx(...)` methods and zero or one parameter can be set by the builder.