
## VaadinBuilder Documentation
A comprehensive [VaadinBuilder tutorial](https://www.georgbeier.de/docs-and-howtos/vaadin_builder_doc)
is maintained on an external website.

### VaadinBuilder Component Index

VaadinBuilder pseudo-methods create a tree of Vaadin components. 
Components are constructed and parametrized declaratively. 
Component creation methods in VaadinBuilder are organized in two groups, containers 
(aka [Layout Components](https://vaadin.com/docs/v8/framework/layout/layout-overview.html) )
and fields (aka [Server-Side Components](https://vaadin.com/docs/v8/framework/components/components-overview.html)), including menues.

A special pseudo-method is `subtree`. It is used to include a whole component
subtree that is typically constructed in a separate class.

Additional components can also be added to the builder using its 
[addCustomContainer()](https://geobe.github.io/vaadin-builder-doc/index.html?de/geobe/util/vaadin/builder/VaadinBuilder.html)
and
[addCustomField()](https://geobe.github.io/vaadin-builder-doc/index.html?de/geobe/util/vaadin/builder/VaadinBuilder.html) methods.

#### Subtree Component

Key | Class Documentation | Tutorial
----|----|----
[subtree](Subtree)| [SubTree](https://geobe.github.io/vaadin-builder-doc/index.html?de/geobe/util/vaadin/builder/SubTree.html)|[SubTree.groovy](https://www.georgbeier.de/docs-and-howtos/vaadin_builder_doc/#subtree)

#### Layout Components

Key | Vaadin Component
----|----
[panel](Panel) | [Panel](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Panel.html)
[window](Window) | [Window](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Window.html)
[popup](PopupView) | [PopupView](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/PopupView.html)
[tabsheet](TabSheet) | [TabSheet](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/TabSheet.html)
[accordion](Accordion) | [Accordion](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Accordion.html)
[custom](CustomComponent) | [CustomComponent](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/CustomComponent.html)
[abslayout](AbsoluteLayout) | [AbsoluteLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/AbsoluteLayout.html)
[gridlayout](GridLayout) | [GridLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/GridLayout.html)
[hsplit](HorizontalSplitPanel) | [HorizontalSplitPanel](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/HorizontalSplitPanel.html)
[vsplit](VerticalSplitPanel) | [VerticalSplitPanel](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/VerticalSplitPanel.html)
[formlayout](FormLayout) | [FormLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/FormLayout.html)
[hlayout](HorizontalLayout) | [HorizontalLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/HorizontalLayout.html)
[vlayout](VerticalLayout) | [VerticalLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/VerticalLayout.html)
[csslayout](CssLayout) | [CssLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/CssLayout.html)


#### Field Components

Key | Vaadin Component
----|----
[button](Button) | [Button](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Button.html)
[checkbox](CheckBox) | [CheckBox](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/CheckBox.html)
[radiobuttongroup](RadioButtonGroup) | [RadioButtonGroup](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/RadioButtonGroup.html)
[checkboxgroup](CheckBoxGroup) | [CheckBoxGroup](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/CheckBoxGroup.html)
[text](TextField) | [TextField](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/TextField.html)
[password](PasswordField) | [PasswordField](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/PasswordField.html)
[textarea](TextArea) | [TextArea](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/TextArea.html)
[richtext](RichTextArea) | [RichTextArea](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/RichTextArea.html)
[date](DateField) | [DateField](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/DateField.html)
[datetime](DateTimeField) | [DateTimeField](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/DateTimeField.html)
[inlinedate](InlineDateField) | [InlineDateField](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/InlineDateField.html)
[combo](ComboBox) | [ComboBox](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/ComboBox.html)
[list](ListSelect) | [ListSelect](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/ListSelect.html)
[nativeselect](NativeSelect) | [NativeSelect](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/NativeSelect.html)
[twincol](TwinColSelect) | [TwinColSelect](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/TwinColSelect.html)
[tree](Tree) | [Tree](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Tree.html)
[slider](Slider) | [Slider](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Slider.html)
[menubar](MenuBar) | [MenuBar](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/MenuBar.html)
[menuitem](MenuItem) | [MenuBar$MenuItem](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/MenuBar$MenuItem.html)
[progress](ProgressBar) | [ProgressBar](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/ProgressBar.html)
[grid](Grid) | [Grid](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Grid.html)
[label](Label) | [Label](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Label.html)
[colorpicker](ColorPicker) | [ColorPicker](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/ColorPicker.html)
[image](Image) | [Image](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Image.html)
[flash](Flash) | [Flash](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Flash.html)
[frame](BrowserFrame) | [BrowserFrame](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/BrowserFrame.html)
[embedded](Embedded) | [Embedded](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Embedded.html)

