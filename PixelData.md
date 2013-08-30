> **Last revision:** ver. 4.2-rc1 - 29 August 2013

> ``[[module omega | Python-Reference#module-omega]]``
> wraps [omega::PixelData](http://omegalib.googlecode.com/svn/refdocs/trunk/html/structomega_1_1_pixel_data.html)
 
### Methods
Method(s)| Description
|---|---|
`getWidth()`, `getHeight()`| Returns the width and height in pixels of the specified image
`beginPixelAccess()` | Starts reading / writing pixels. The pixel access methods are available only after this call.
`endPixelAccess()` | Stops reading / writing pixels.
`int getPixelR(int x, int y)` | Read the red component of the pixel at the specified position. Returns -1 if the pixel is out of bounds. The value is returned as a byte (0-255)
`int getPixelG(int x, int y)` | Read the green component of the pixel at the specified position. Returns -1 if the pixel is out of bounds. The value is returned as a byte (0-255)
`int getPixelB(int x, int y)` | Read the green component of the pixel at the specified position. Returns -1 if the pixel is out of bounds. The value is returned as a byte (0-255)
`int getPixelA(int x, int y)` | Read the green component of the pixel at the specified position. Return 255 if the image has no alpha channel. Returns -1 if the pixel is out of bounds. The value is returned as a byte (0-255)
`setPixel(int x, int y, int r, int g, int b, int a)` | Set a pixel at the specified position. Pixel components should be specified as byte values (0-255). Alpha is ignored for images without an alpha channel.
