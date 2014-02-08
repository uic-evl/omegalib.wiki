> [[module omegaToolkit | Python-Reference#module-omegatoolkit]]
> wraps the [omegaTookit::ui::MenuManager](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomega_toolkit_1_1ui_1_1_menu_manager.html)

Offers a simple to use menu system to control applications.

### Methods
Method(s)| Description
|---|---|
static `MenuManager createAndInitialize()` | Creates a new instance of the MenManager and initializes it
`Menu createMenu(name)`| Creates a new menu and returns it. See [[Menu]].
`setMainMenu(Menu menu)`, `Menu getMainMenu()`| Gets or Sets the main menu (it will be opened when a system-specific key or button will be pressed). See [[Menu]]

### Examples

#### Basic

```python
	# Create an empty menu and set it as the main menu
	mm = MenuManager.createAndInitialize()
	menu = mm.createMenu('menu')
	mm.setMainMenu(menu)
```

