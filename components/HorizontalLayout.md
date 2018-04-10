## VaadinBuilder Component Documentation

### Properties Handled Specifically by VaadinBuilder

Properties || ` ` 
----|----|----
__Property__ | __Value Type__ | __Doc__
uikey | String | unique key that identifies component in the builder component map, see [Specials](Special-Features)
alignment | [Alignment](https://vaadin.com/api/com/vaadin/ui/Alignment.html) | [align component](https://vaadin.com/api/com/vaadin/ui/AbstractOrderedLayout.html#setComponentAlignment-com.vaadin.ui.Component-com.vaadin.ui.Alignment-) if parent layout is an instance of [AbstractOrderedLayout](https://vaadin.com/api/com/vaadin/ui/AbstractOrderedLayout.html)
gridPosition | [int,int] | set component position if parent container is an instance of [GridLayout](https://vaadin.com/api/com/vaadin/ui/GridLayout.html), see [GridLayout.addComponent()](https://vaadin.com/api/com/vaadin/ui/GridLayout.html#addComponent-com.vaadin.ui.Component-int-int-)
gridPosition | [int,int,int,int] | set component position if parent container is an instance of [GridLayout](https://vaadin.com/api/com/vaadin/ui/GridLayout.html), see [GridLayout.addComponent()](https://vaadin.com/api/com/vaadin/ui/GridLayout.html#addComponent-com.vaadin.ui.Component-int-int-int-int-)

### Supported Field Properties for Component Key **hlayout**

hlayout || [HorizontalLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/HorizontalLayout.html) 
----|----|----
__Property__ | __Value Type__ | __Vaadin Doc__
componentsAndExpand | [com.vaadin.ui.Component] | [addComponentsAndExpand](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/HorizontalLayout.html#addComponentsAndExpand-com.vaadin.ui.Component...-)
**from** | [AbstractOrderedLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/AbstractOrderedLayout.html) |
component | [interface Component](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/Component.html) | [addComponent](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractOrderedLayout.html#addComponent-com.vaadin.ui.Component-)
componentAsFirst | [interface Component](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/Component.html) | [addComponentAsFirst](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractOrderedLayout.html#addComponentAsFirst-com.vaadin.ui.Component-)
layoutClickListener | [interface LayoutClickListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/event/LayoutEvents.LayoutClickListener.html) | [addLayoutClickListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractOrderedLayout.html#addLayoutClickListener-com.vaadin.event.LayoutEvents.LayoutClickListener-)
defaultComponentAlignment | Alignment | [setDefaultComponentAlignment](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractOrderedLayout.html#setDefaultComponentAlignment-com.vaadin.ui.Alignment-)
margin | MarginInfo | [setMargin](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractOrderedLayout.html#setMargin-com.vaadin.shared.ui.MarginInfo-)
margin | boolean | [setMargin](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractOrderedLayout.html#setMargin-boolean-)
spacing | boolean | [setSpacing](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractOrderedLayout.html#setSpacing-boolean-)
**from** | [AbstractLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/AbstractLayout.html) |
**from** | [AbstractComponentContainer](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/AbstractComponentContainer.html) |
component | [interface Component](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/Component.html) | [addComponent](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponentContainer.html#addComponent-com.vaadin.ui.Component-)
componentAttachListener | [interface ComponentAttachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/HasComponents.ComponentAttachListener.html) | [addComponentAttachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponentContainer.html#addComponentAttachListener-com.vaadin.ui.HasComponents.ComponentAttachListener-)
componentDetachListener | [interface ComponentDetachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/HasComponents.ComponentDetachListener.html) | [addComponentDetachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponentContainer.html#addComponentDetachListener-com.vaadin.ui.HasComponents.ComponentDetachListener-)
components | [com.vaadin.ui.Component] | [addComponents](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponentContainer.html#addComponents-com.vaadin.ui.Component...-)
**from** | [AbstractComponent](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/AbstractComponent.html) |
contextClickListener | [interface ContextClickListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/event/ContextClickEvent.ContextClickListener.html) | [addContextClickListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#addContextClickListener-com.vaadin.event.ContextClickEvent.ContextClickListener-)
listener | [interface Listener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/Component.Listener.html) | [addListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#addListener-com.vaadin.ui.Component.Listener-)
shortcutListener | ShortcutListener | [addShortcutListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#addShortcutListener-com.vaadin.event.ShortcutListener-)
styleName | String | [addStyleName](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#addStyleName-java.lang.String-)
caption | String | [setCaption](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setCaption-java.lang.String-)
captionAsHtml | boolean | [setCaptionAsHtml](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setCaptionAsHtml-boolean-)
componentError | [interface ErrorMessage](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/server/ErrorMessage.html) | [setComponentError](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setComponentError-com.vaadin.server.ErrorMessage-)
data | Object | [setData](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setData-java.lang.Object-)
debugId | String | [setDebugId](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setDebugId-java.lang.String-)
description | String | [setDescription](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setDescription-java.lang.String-)
enabled | boolean | [setEnabled](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setEnabled-boolean-)
height | String | [setHeight](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setHeight-java.lang.String-)
heightUndefined | null | [setHeightUndefined](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setHeightUndefined-null-)
icon | [interface Resource](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/server/Resource.html) | [setIcon](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setIcon-com.vaadin.server.Resource-)
id | String | [setId](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setId-java.lang.String-)
locale | Locale | [setLocale](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setLocale-java.util.Locale-)
parent | [interface HasComponents](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/HasComponents.html) | [setParent](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setParent-com.vaadin.ui.HasComponents-)
primaryStyleName | String | [setPrimaryStyleName](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setPrimaryStyleName-java.lang.String-)
responsive | boolean | [setResponsive](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setResponsive-boolean-)
sizeFull | null | [setSizeFull](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setSizeFull-null-)
sizeUndefined | null | [setSizeUndefined](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setSizeUndefined-null-)
styleName | String | [setStyleName](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setStyleName-java.lang.String-)
visible | boolean | [setVisible](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setVisible-boolean-)
width | String | [setWidth](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setWidth-java.lang.String-)
widthUndefined | null | [setWidthUndefined](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractComponent.html#setWidthUndefined-null-)
**from** | [AbstractClientConnector](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/server/AbstractClientConnector.html) |
attachListener | [interface AttachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/server/ClientConnector.AttachListener.html) | [addAttachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/server/AbstractClientConnector.html#addAttachListener-com.vaadin.server.ClientConnector.AttachListener-)
detachListener | [interface DetachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/server/ClientConnector.DetachListener.html) | [addDetachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/server/AbstractClientConnector.html#addDetachListener-com.vaadin.server.ClientConnector.DetachListener-)
errorHandler | [interface ErrorHandler](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/server/ErrorHandler.html) | [setErrorHandler](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/server/AbstractClientConnector.html#setErrorHandler-com.vaadin.server.ErrorHandler-)
