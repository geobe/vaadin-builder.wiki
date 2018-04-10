## VaadinBuilder Component Documentation

### Properties Handled Specifically by VaadinBuilder

Properties || ` ` 
----|----|----
__Property__ | __Value Type__ | __Doc__
uikey | String | unique key that identifies component in the builder component map, see [Specials](Special-Features)
alignment | [Alignment](https://vaadin.com/api/com/vaadin/ui/Alignment.html) | [align component](https://vaadin.com/api/com/vaadin/ui/AbstractOrderedLayout.html#setComponentAlignment-com.vaadin.ui.Component-com.vaadin.ui.Alignment-) if parent layout is an instance of [AbstractOrderedLayout](https://vaadin.com/api/com/vaadin/ui/AbstractOrderedLayout.html)
gridPosition | [int,int] | set component position if parent container is an instance of [GridLayout](https://vaadin.com/api/com/vaadin/ui/GridLayout.html), see [GridLayout.addComponent()](https://vaadin.com/api/com/vaadin/ui/GridLayout.html#addComponent-com.vaadin.ui.Component-int-int-)
gridPosition | [int,int,int,int] | set component position if parent container is an instance of [GridLayout](https://vaadin.com/api/com/vaadin/ui/GridLayout.html), see [GridLayout.addComponent()](https://vaadin.com/api/com/vaadin/ui/GridLayout.html#addComponent-com.vaadin.ui.Component-int-int-int-int-)

### Supported Field Properties for Component Key **combo**

combo || [ComboBox](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/ComboBox.html) 
----|----|----
__Property__ | __Value Type__ | __Vaadin Doc__
blurListener | [interface BlurListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/event/FieldEvents.BlurListener.html) | [addBlurListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#addBlurListener-com.vaadin.event.FieldEvents.BlurListener-)
focusListener | [interface FocusListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/event/FieldEvents.FocusListener.html) | [addFocusListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#addFocusListener-com.vaadin.event.FieldEvents.FocusListener-)
valueChangeListener | [interface ValueChangeListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/data/HasValue.ValueChangeListener.html) | [addValueChangeListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#addValueChangeListener-com.vaadin.data.HasValue.ValueChangeListener-)
dataProvider | ListDataProvider | [setDataProvider](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setDataProvider-com.vaadin.data.provider.ListDataProvider-)
emptySelectionAllowed | boolean | [setEmptySelectionAllowed](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setEmptySelectionAllowed-boolean-)
emptySelectionCaption | String | [setEmptySelectionCaption](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setEmptySelectionCaption-java.lang.String-)
itemCaptionGenerator | [interface ItemCaptionGenerator](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/ItemCaptionGenerator.html) | [setItemCaptionGenerator](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setItemCaptionGenerator-com.vaadin.ui.ItemCaptionGenerator-)
itemIconGenerator | [interface IconGenerator](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/IconGenerator.html) | [setItemIconGenerator](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setItemIconGenerator-com.vaadin.ui.IconGenerator-)
items | interface java.util.stream.Stream | [setItems](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setItems-java.util.stream.Stream-)
items | [java.lang.Object] | [setItems](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setItems-T...-)
items | interface java.util.Collection | [setItems](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setItems-java.util.Collection-)
newItemHandler | [interface NewItemHandler](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/ComboBox.NewItemHandler.html) | [setNewItemHandler](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setNewItemHandler-com.vaadin.ui.ComboBox.NewItemHandler-)
pageLength | int | [setPageLength](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setPageLength-int-)
placeholder | String | [setPlaceholder](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setPlaceholder-java.lang.String-)
popupWidth | String | [setPopupWidth](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setPopupWidth-java.lang.String-)
scrollToSelectedItem | boolean | [setScrollToSelectedItem](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setScrollToSelectedItem-boolean-)
styleGenerator | [interface StyleGenerator](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/ui/StyleGenerator.html) | [setStyleGenerator](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setStyleGenerator-com.vaadin.ui.StyleGenerator-)
textInputAllowed | boolean | [setTextInputAllowed](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/ComboBox.html#setTextInputAllowed-boolean-)
**from** | [AbstractSingleSelect](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/AbstractSingleSelect.html) |
selectionListener | [interface SingleSelectionListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/event/selection/SingleSelectionListener.html) | [addSelectionListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractSingleSelect.html#addSelectionListener-com.vaadin.event.selection.SingleSelectionListener-)
valueChangeListener | [interface ValueChangeListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/index.html?com/vaadin/data/HasValue.ValueChangeListener.html) | [addValueChangeListener](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractSingleSelect.html#addValueChangeListener-com.vaadin.data.HasValue.ValueChangeListener-)
readOnly | boolean | [setReadOnly](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractSingleSelect.html#setReadOnly-boolean-)
requiredIndicatorVisible | boolean | [setRequiredIndicatorVisible](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractSingleSelect.html#setRequiredIndicatorVisible-boolean-)
selectedItem | Object | [setSelectedItem](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractSingleSelect.html#setSelectedItem-java.lang.Object-)
value | Object | [setValue](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractSingleSelect.html#setValue-java.lang.Object-)
**from** | [AbstractListing](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/AbstractListing.html) |
tabIndex | int | [setTabIndex](https://vaadin.com/download/release/8.3/8.3.2/docs/api/com/vaadin/ui/AbstractListing.html#setTabIndex-int-)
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
