
## VaadinBuilder Component Index

VaadinBuilder components **are** Vaadin components (with one exception)! 
They are just constructed and parametrized declaratively. 
They are pooled in VaadinBuilder into two groups, containers 
(aka [Layout Components](https://vaadin.com/docs/v8/framework/layout/layout-overview.html) )
and fields (aka [Server-Side Components](https://vaadin.com/docs/v8/framework/components/components-overview.html)).

A special component is `subtree`. It is used to include a whole component
subtree that is defined in a separate class.

Alignment properties [are handled differently](Special-Features) to Vaadin.
And you can also add additional components to the builder using its 
[addCustomContainer()](https://geobe.github.io/vaadin-builder-doc/index.html?de/geobe/util/vaadin/builder/VaadinBuilder.html)
and
[addCustomField()](https://geobe.github.io/vaadin-builder-doc/index.html?de/geobe/util/vaadin/builder/VaadinBuilder.html) methods.

### Subtree Component

Key | Class Documentation
----|----
[subtree](Subtree)| [SubTree](https://geobe.github.io/vaadin-builder-doc/index.html?de/geobe/util/vaadin/builder/SubTree.html)

### Layout Components

Key | Vaadin Component
----|----
[panel](components/Panel) | [Panel](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Panel.html)
[window](components/Window) | [Window](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Window.html)
[popup](components/PopupView) | [PopupView](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/PopupView.html)
[tabsheet](components/TabSheet) | [TabSheet](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/TabSheet.html)
[accordion](components/Accordion) | [Accordion](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Accordion.html)
[custom](components/CustomComponent) | [CustomComponent](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/CustomComponent.html)
[abslayout](components/AbsoluteLayout) | [AbsoluteLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/AbsoluteLayout.html)
[gridlayout](components/GridLayout) | [GridLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/GridLayout.html)
[hsplit](components/HorizontalSplitPanel) | [HorizontalSplitPanel](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/HorizontalSplitPanel.html)
[vsplit](components/VerticalSplitPanel) | [VerticalSplitPanel](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/VerticalSplitPanel.html)
[formlayout](components/FormLayout) | [FormLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/FormLayout.html)
[hlayout](components/HorizontalLayout) | [HorizontalLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/HorizontalLayout.html)
[vlayout](components/VerticalLayout) | [VerticalLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/VerticalLayout.html)
[csslayout](components/CssLayout) | [CssLayout](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/CssLayout.html)


### Field Components

Key | Vaadin Component
----|----
[button](components/Button) | [Button](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Button.html)
[checkbox](components/CheckBox) | [CheckBox](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/CheckBox.html)
[radiobuttongroup](components/RadioButtonGroup) | [RadioButtonGroup](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/RadioButtonGroup.html)
[checkboxgroup](components/CheckBoxGroup) | [CheckBoxGroup](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/CheckBoxGroup.html)
[text](components/TextField) | [TextField](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/TextField.html)
[password](components/PasswordField) | [PasswordField](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/PasswordField.html)
[textarea](components/TextArea) | [TextArea](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/TextArea.html)
[richtext](components/RichTextArea) | [RichTextArea](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/RichTextArea.html)
[date](components/DateField) | [DateField](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/DateField.html)
[inlinedate](components/InlineDateField) | [InlineDateField](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/InlineDateField.html)
[combo](components/ComboBox) | [ComboBox](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/ComboBox.html)
[list](components/ListSelect) | [ListSelect](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/ListSelect.html)
[nativeselect](components/NativeSelect) | [NativeSelect](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/NativeSelect.html)
[twincol](components/TwinColSelect) | [TwinColSelect](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/TwinColSelect.html)
[tree](components/Tree) | [Tree](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Tree.html)
[slider](components/Slider) | [Slider](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Slider.html)
[menubar](components/MenuBar) | [MenuBar](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/MenuBar.html)
[menuitem](components/MenuItem) | [MenuBar$MenuItem](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/MenuBar$MenuItem.html)
[progress](components/ProgressBar) | [ProgressBar](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/ProgressBar.html)
[grid](components/Grid) | [Grid](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Grid.html)
[label](components/Label) | [Label](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Label.html)
[colorpicker](components/ColorPicker) | [ColorPicker](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/ColorPicker.html)
[image](components/Image) | [Image](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Image.html)
[flash](components/Flash) | [Flash](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Flash.html)
[frame](components/BrowserFrame) | [BrowserFrame](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/BrowserFrame.html)
[embedded](components/Embedded) | [Embedded](https://vaadin.com/download/release/8.3/8.3.2/docs/api//index.html?com/vaadin/ui/Embedded.html)

