This page offers extended information on how to develop applications for omegalib.

## Omegalib Binaries

Currently, precompiled versions of omegalib are available for windows only. You can compile your own version of omegalib on linux or osx following the instructions in [Building]
	
### Releases
For each release you can read release notes in the [ReleaseNotes] page.
The current developer version is the most up to date, but the binaries **may not** contain all the features listed in the release notes page (some of them may still be on the source repository only).

The current release is **version 4.2-alpha2**
- [Download Zip](https://github.com/febret/omegalib-windows/archive/master.zip) 
- [Go to GitHub Repository](https://github.com/febret/omegalib-windows)

### Note on Windows 8
omegalib will work fine on Windows 8 systems without enabling compatibility mode. If you get a `0xc000007b` startup error when you launch orun, you may have to install an old version of the .Net framework (2.x) on your machine.

### Additional precompiled libraries

#### osgEarth
Download this binary package to open .earth files in omegalib. The binary package is offered for Windows only. On other platforms, manually download and build GDAL and osgEarth.
- osgEarth + GDAL (Windows 32bit) [Download Zip](https://dl.dropbox.com/shz/tkp9j5rmb7f0pvu/ntz_6dW2C4/osgEarth-win32?token_hash=AAGQ6Ez1UOs5FrImDm7E7XtgZN0r2tP1JyMSvBqxnQwgbQ&top_level_offset=9)