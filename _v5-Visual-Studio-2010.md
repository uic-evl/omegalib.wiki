> **DEPRECATED** This page contains old information about Visual Studio 2010 support. VS2010 builds could still work but are unsupported starting with v6.0

# Visual Studio 2010
omegalib supports builds in visual studio 2008 and 2010. Both 32 and 64 bit builds should work, but currently only
Visual studio 2010 32 bit builds are tested regularly.

## Troubleshooting ##
### "the omegalib build fails with error C3859: virtual memory range for PCH exceeded; please recompile with a command line option of '-Zm120' or greater" ###
> **Updated:** ver. 4.2 - 16 August 2013

Just add the suggested option in the Visual Studio Project property page:
<p align="middle"><img src="https://f.cloud.github.com/assets/4543642/978462/a6633b76-06bd-11e3-9838-b3b41f23fc82.png" width="600"/></p>

using ` /Zm500` should fix the problem.

### "When building omegalib from scratch with equalizer enabled the build fails with the compiler complaining about not finding `lexer.cpp` or `parser.hpp`"  ###
This error is due to some incorrect dependencies in the equalizer project, and visual studio spawning multiple compiler processes on multiprocessor machines. Simply ignore the error and build the solution again. After one-two additional builds the problem should go away. This won't happen anymore, unless you rebuild omegalib from scratch.

### "When enabling DirectInput support, the build fails because `hidsdi.h` is not found" ###
For DirectInput to work, you have to make sure the Visual Studio compiler searches for DirectInput headers from the windows DDK.
<p align="middle"><img src="http://omegalib.googlecode.com/svn/wiki/DirectInputConfig.png" width="500"/></p><p align="middle">
*^Make sure the WinDDK include directory is the first one in the include directories section under Project Options >> Projects and Solutions >> VC++ Directories^*
</p>

### "The build fails because the equalizer header 'api.h' is not found" ###
Similar to the 'lexer.cpp' error. Sometimes building again all that is needed to solve the problem. Otherwise, to make sure it goes away, build equalizer separately (see the picture) the do the same for the omega project
<p align="middle"><img src="http://omegalib.googlecode.com/svn/wiki/HOWTO2.png" width="500"/></p><p align="middle">
*^How to build equalizer separately to solve this error.^*
</p>

### "In Debug mode the build succeeds but the program will fail running with a 0xc0150002 error" ###
Some of the libraries used internally by omegalib need the Visual Studio 2008 Debug CRT to run.
To solve this issue install Visual C++ Express 2008 (post link)

### "The build fails because svn complains: the equalizer build directory is not a working copy" ###
The cause of this error is unclear, and so far it happened on only one virtual machine install. Equalizer and omegalib actually build fine with this error, but Visual Studio will keep complaining about it.

A workaround is to **exclude** the equalizer project from the build after building the entire project the fist time (see the **Speeding up builds** tip in the general tips & tricks section)

### Other reasons for build failure ###
Make sure that the path to your source and build directories **does not contain spaces**
For example:
`C:/Users/Me/omegalib/build` is fine
`C:/Users/Alessandro Febretti/omegalib/build` is not.


## General Tips & Tricks ##

### Speeding up builds ###
After the first build, it is possible to speed up successive builds by unloading projects in the 3rdparty folder. These dependencies need to be built only once per configuration, so they can be disabled after the first build. This way, the build system won't have to go through them to check if they are up to date. 
<p align="middle"><img src="http://omegalib.googlecode.com/svn/wiki/UnloadProjects.png" width="300"/></p><p align="middle">
*^To unload third party projects, right-click on the 3rdparty folder and select "Unload Projects in Solution Folder"^*
