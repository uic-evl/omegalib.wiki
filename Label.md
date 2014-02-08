> [[module omegaToolkit | Python-Reference#module-omegatoolkit]]
> extends [[Widget]]
> wraps [omegaTookit::ui::Label](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomega_toolkit_1_1ui_1_1_label.html)

### Methods
Method(s)| Description
|---|---|
static `Label create(Container parent)` | Creates a new Label widget, inside the specified [[Container]].
`string getText()`, `setText(string name)`| Gets or sets the label for the label
`setColor(Color color)`| Sets the label color (see [[Color]]). Example: `label.setColor(Color('white'))`
`setFont(fontName)`| Sets the label font using a `<font> <size>` string. Example: `label.setFont('fonts/arial.ttf 20')`

### Styles
In addition to widget style, `Label` supports the following additional styles:
- `font`: sets the font used by the label. The style is a font name followed by a font size. Example: <code> label.setStyleValue('font', 'fonts/arial.ttf 20') </code>
- `color`: sets the font color used by the label. Example: <code> label.setStyleValue('color', 'red') </code>
- `align`: sets the font alignment used by the label. Alignment format is `<vertical>-<horizontal>`, where vertical is one of `top`, `middle`, `bottom` and horizontal is one of `left`, `center`, `right`. Example: <code> label.setStyleValue('align', 'middle-left') </code>
