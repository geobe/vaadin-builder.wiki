## VaadinBuilder Component Documentation

### Properties Handled Specifically by VaadinBuilder

Properties || ` ` 
----|----|----
__Property__ | __Value Type__ | __Doc__
uikey | String | unique key that identifies component in the builder component map, see [Specials](Special-Features)
alignment | [Alignment](https://vaadin.com/api/com/vaadin/ui/Alignment.html) | [align component](https://vaadin.com/api/com/vaadin/ui/AbstractOrderedLayout.html#setComponentAlignment-com.vaadin.ui.Component-com.vaadin.ui.Alignment-) if parent layout is an instance of [AbstractOrderedLayout](https://vaadin.com/api/com/vaadin/ui/AbstractOrderedLayout.html)
gridPosition | [int,int] | set component position if parent container is an instance of [GridLayout](https://vaadin.com/api/com/vaadin/ui/GridLayout.html), see [GridLayout.addComponent()](https://vaadin.com/api/com/vaadin/ui/GridLayout.html#addComponent-com.vaadin.ui.Component-int-int-)
gridPosition | [int,int,int,int] | set component position if parent container is an instance of [GridLayout](https://vaadin.com/api/com/vaadin/ui/GridLayout.html), see [GridLayout.addComponent()](https://vaadin.com/api/com/vaadin/ui/GridLayout.html#addComponent-com.vaadin.ui.Component-int-int-int-int-)

### Supported Field Properties for Component Key **menuitem**

menuitem || [MenuBar$MenuItem](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/MenuBar$MenuItem.html) 
----|----|----
__Property__ | __Value Type__ | __Vaadin Doc__
separator | null | [addSeparator](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/MenuBar/MenuItem.html#addSeparator-null-)
separatorBefore | MenuBar | [addSeparatorBefore](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/MenuBar/MenuItem.html#addSeparatorBefore-com.vaadin.ui.MenuBar.MenuItem-)
checkable | boolean | [setCheckable](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/MenuBar/MenuItem.html#setCheckable-boolean-)
checked | boolean | [setChecked](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/MenuBar/MenuItem.html#setChecked-boolean-)
command | [interface Command](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/MenuBar.Command.html) | [setCommand](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/MenuBar/MenuItem.html#setCommand-com.vaadin.ui.MenuBar.Command-)
description | String | [setDescription](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/MenuBar/MenuItem.html#setDescription-java.lang.String-)
enabled | boolean | [setEnabled](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/MenuBar/MenuItem.html#setEnabled-boolean-)
icon | [interface Resource](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/server/Resource.html) | [setIcon](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/MenuBar/MenuItem.html#setIcon-com.vaadin.server.Resource-)
styleName | String | [setStyleName](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/MenuBar/MenuItem.html#setStyleName-java.lang.String-)
text | String | [setText](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/MenuBar/MenuItem.html#setText-java.lang.String-)
visible | boolean | [setVisible](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/MenuBar/MenuItem.html#setVisible-boolean-)
