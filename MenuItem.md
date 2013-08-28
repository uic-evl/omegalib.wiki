> ``[[module omegaToolkit | Python-Reference#module-omegaToolkit]]``
> wraps [omegaTookit::ui::Menu](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomega_toolkit_1_1ui_1_1_menu_item.html)

Represents an item in a menu

### Methods
Method(s)| Description
|---|---|
`getText()`, `setText(string)`| Gets or sets the label for the menu item
`getDescription()`, `setDescription(string)`| Gets or sets the description for the menu item
`getCommand()`, `setCommand(string)`| Gets or sets the script command to be executed when the menu item is activated or changed
`isChecked()`, `setChecked(value)`| Gets or sets the checked status for checkbox menu items
`getUserTag()`, `setUserTag(value)`| Gets or sets a string user tag associated to this menu item
`getSubMenu()`| Returns the sub menu attached to this menu item. Valid only for `MenuItem.SubMenu` item types
`getWidget()`| Returns the a reference to the widget representing this menu item
`getSlider()`| Returns a reference to a `Slider` widget if this menu item is a slider. Returns `None` otherwise
`getImage()`| Returns a reference to an `Image` widget if this menu item is an image. Returns `None` otherwise
`getContainer()`| Returns a reference to a `Container` widget if this menu item is a container. Returns `None` otherwise
`getButton()`| Returns a reference to a `Button` widget if this menu item is a button. Returns `None` otherwise
`setImage(image)`| Sets the image for this menu item. Image and Button menu items support images
