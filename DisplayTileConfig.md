> [[module omega | Python-Reference#module-omega]]
> wraps [omega::DisplayTileConfig](http://omegalib.googlecode.com/svn/refdocs/trunk/html/structomega_1_1_display_tile_config.html) 

> **Last revision:** ver. 4.2-alpha5 - 26 Aug 2013

| Property | Description |
|---|---|
`StereoMode stereoMode` | Sets the tile stereo mode. See the [StereoMode enumeration](DisplayConfig#stereomode) for more information.
`bool enabled` | If set to true, rendering will be performed for this tile.
`Vector3 topLeft`, `Vector3 bottomLeft`, `Vector3 bottomRight` | The tile corners (see [[Vector]]3)