## VaadinBuilder Component Documentation

### Properties Handled Specifically by VaadinBuilder

Properties || ` ` 
----|----|----
__Property__ | __Value Type__ | __Doc__
uikey | String | unique key that identifies component in the builder component map, see [Specials](Special-Features)
alignment | [Alignment](https://vaadin.com/api/com/vaadin/ui/Alignment.html) | [align component](https://vaadin.com/api/com/vaadin/ui/AbstractOrderedLayout.html#setComponentAlignment-com.vaadin.ui.Component-com.vaadin.ui.Alignment-) if parent layout is an instance of [AbstractOrderedLayout](https://vaadin.com/api/com/vaadin/ui/AbstractOrderedLayout.html)
gridPosition | [int,int] | set component position if parent container is an instance of [GridLayout](https://vaadin.com/api/com/vaadin/ui/GridLayout.html), see [GridLayout.addComponent()](https://vaadin.com/api/com/vaadin/ui/GridLayout.html#addComponent-com.vaadin.ui.Component-int-int-)
gridPosition | [int,int,int,int] | set component position if parent container is an instance of [GridLayout](https://vaadin.com/api/com/vaadin/ui/GridLayout.html), see [GridLayout.addComponent()](https://vaadin.com/api/com/vaadin/ui/GridLayout.html#addComponent-com.vaadin.ui.Component-int-int-int-int-)

### Supported Field Properties for Component Key **window**

window || [Window](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Window.html) 
----|----|----
__Property__ | __Value Type__ | __Vaadin Doc__
blurListener | [interface BlurListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/event/FieldEvents.BlurListener.html) | [addBlurListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#addBlurListener-com.vaadin.event.FieldEvents.BlurListener-)
closeListener | [interface CloseListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/Window.CloseListener.html) | [addCloseListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#addCloseListener-com.vaadin.ui.Window.CloseListener-)
focusListener | [interface FocusListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/event/FieldEvents.FocusListener.html) | [addFocusListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#addFocusListener-com.vaadin.event.FieldEvents.FocusListener-)
resizeListener | [interface ResizeListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/Window.ResizeListener.html) | [addResizeListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#addResizeListener-com.vaadin.ui.Window.ResizeListener-)
windowModeChangeListener | [interface WindowModeChangeListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/Window.WindowModeChangeListener.html) | [addWindowModeChangeListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#addWindowModeChangeListener-com.vaadin.ui.Window.WindowModeChangeListener-)
windowOrderChangeListener | [interface WindowOrderChangeListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/Window.WindowOrderChangeListener.html) | [addWindowOrderChangeListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#addWindowOrderChangeListener-com.vaadin.ui.Window.WindowOrderChangeListener-)
assistiveDescription | [com.vaadin.ui.Component] | [setAssistiveDescription](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setAssistiveDescription-com.vaadin.ui.Component...-)
assistivePostfix | String | [setAssistivePostfix](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setAssistivePostfix-java.lang.String-)
assistivePrefix | String | [setAssistivePrefix](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setAssistivePrefix-java.lang.String-)
assistiveRole | WindowRole | [setAssistiveRole](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setAssistiveRole-com.vaadin.shared.ui.window.WindowRole-)
closable | boolean | [setClosable](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setClosable-boolean-)
draggable | boolean | [setDraggable](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setDraggable-boolean-)
modal | boolean | [setModal](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setModal-boolean-)
parent | [interface HasComponents](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/HasComponents.html) | [setParent](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setParent-com.vaadin.ui.HasComponents-)
positionX | int | [setPositionX](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setPositionX-int-)
positionY | int | [setPositionY](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setPositionY-int-)
resizable | boolean | [setResizable](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setResizable-boolean-)
resizeLazy | boolean | [setResizeLazy](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setResizeLazy-boolean-)
tabStopBottomAssistiveText | String | [setTabStopBottomAssistiveText](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setTabStopBottomAssistiveText-java.lang.String-)
tabStopEnabled | boolean | [setTabStopEnabled](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setTabStopEnabled-boolean-)
tabStopTopAssistiveText | String | [setTabStopTopAssistiveText](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setTabStopTopAssistiveText-java.lang.String-)
windowMode | WindowMode | [setWindowMode](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Window.html#setWindowMode-com.vaadin.shared.ui.window.WindowMode-)
**from** | [Panel](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Panel.html) |
action | Action | [addAction](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Panel.html#addAction-com.vaadin.event.Action-)
actionHandler | [interface Handler](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/event/Action.Handler.html) | [addActionHandler](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Panel.html#addActionHandler-com.vaadin.event.Action.Handler-)
clickListener | [interface ClickListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/event/MouseEvents.ClickListener.html) | [addClickListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Panel.html#addClickListener-com.vaadin.event.MouseEvents.ClickListener-)
caption | String | [setCaption](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Panel.html#setCaption-java.lang.String-)
scrollLeft | int | [setScrollLeft](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Panel.html#setScrollLeft-int-)
scrollTop | int | [setScrollTop](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Panel.html#setScrollTop-int-)
tabIndex | int | [setTabIndex](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/Panel.html#setTabIndex-int-)
**from** | [AbstractSingleComponentContainer](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/AbstractSingleComponentContainer.html) |
componentAttachListener | [interface ComponentAttachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/HasComponents.ComponentAttachListener.html) | [addComponentAttachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractSingleComponentContainer.html#addComponentAttachListener-com.vaadin.ui.HasComponents.ComponentAttachListener-)
componentDetachListener | [interface ComponentDetachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/HasComponents.ComponentDetachListener.html) | [addComponentDetachListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractSingleComponentContainer.html#addComponentDetachListener-com.vaadin.ui.HasComponents.ComponentDetachListener-)
content | [interface Component](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/Component.html) | [setContent](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractSingleComponentContainer.html#setContent-com.vaadin.ui.Component-)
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
