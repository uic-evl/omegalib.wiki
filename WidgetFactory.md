> ``[[module omegaToolkit | Python-Reference#module-omegaToolkit]]``
> wraps [omegaTookit::ui::WidgetFactory](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomega_toolkit_1_1ui_1_1_widget_factory.html)

Use this class to create ui widgets.

> A quicker way to create default widgets is to use the `create` methods on them. For example, `Button.create` is the same as `WidgetFactory.createButton` but does not force you to choose a widget name.

### Methods
Method(s)| Description
|---|---|
`createButton(name, container)`| Creates a button widget
`createSlider(name, container)`| Creates a slider widget
`createCheckButton(name, container)`| Creates a check button widget
`createImage(name, container)`| Creates an image widget
`createLabel(name, container, text)`| Creates a label widget
`createContainer(name, container, layout)`| Creates an container widget with the specified layout

### Container layouts
The method `createContainer()` can specify a layout for containers. The layout is a value from the `ContainerLayout` enumeration. The `ContainerLayout` enumeration contains the following values: `LayoutFree`, `LayoutHorizontal`, `LayoutVertical`, `LayoutGrid`
