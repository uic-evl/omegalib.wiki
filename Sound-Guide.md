> **Last revision:** ver. 1.0 - 16 August 2013

This page introduces the Omicron SoundAPI which is integrated into Omegalib to provide audio feedback for applications. Some of the features of the SoundAPI are:

 * Playing mono .wav files from a location in virtual space and localizing the audio across a speaker array
 * Playing stereo .wav files as a 2-channel background audio track
 * Modifying the attributes of the sound during runtime (looping, volume, pitch)
 * Full documentation: [Omicron SoundAPI Reference](https://github.com/uic-evl/omicron/wiki/SoundAPIReference)

This guide will cover the following topics:

 * Installing and configuring a CAVE2 SuperCollider sound server
 * Configuring Omegalib to connect to your sound server
 * Adding sounds to your Omegalib application in C++ or Python


### Installing SuperCollider on Windows for CAVE2 Desktop Development

Required:
 * SuperCollider ([[http://supercollider.sourceforge.net/downloads/]])
 * CAVE2 Desktop Development Configuration ([[https://github.com/uic-evl/cave2-audio-server/blob/master/cave2_osc_desktop.scd]])

1. Download the required files and install SuperCollider.
   - For 'cave2_osc_desktop.scd', click 'view raw' to download.
2. Create a directory to be the sound server root (such as C:\SoundServer) and place 'cave2_osc_desktop.scd' in that directory.
3. Configure the sound server:
   - Line 18 of 'cave2_osc_desktop.scd' specifies the root directory sounds will be placed
   - This is the default for CAVE2. Change this to "C:/SoundServer/sounds/"
```
// This specifies the base directory of all sounds
// Note: make sure the path ends with a '/'
var soundPath = "/Users/evldemo/sounds"; 
```

4. Create a batch script to run the server
   - Create a file called 'SoundServer.bat', open in a text editor, and type the following:
```
@echo Off
REM Path to local SuperCollider Install
cd "C:\Program Files (x86)\SuperCollider-3.6.3"

REM Path to SuperCollider configuration script
sclang.exe "C:/SoundServer/cave2_osc_desktop.scd"
```
5. Run SoundServer.bat to start the sound server!

### Installing SuperCollider on OSX for CAVE2 Desktop Development

1. Magic
2. Done

### Configuring Omegalib to connect to a CAVE2 Sound Server

1. Open default.cfg in your Omegalib install and uncomment a sound enabled configuration (like desktop-sound.cfg)
```
config:
{
//systemConfig = "system/desktop.cfg";
systemConfig = "system/desktop-sound.cfg";
//systemConfig = "evl/lyra-xinerama.cfg";
//systemConfig = "system/test-multipipe.cfg";
//systemConfig = "system/cave-emu.cfg";
//systemConfig = "system/test-multinode.cfg";
//systemConfig = "system/test-customTile.cfg";
//systemConfig = "system/test-wand-emulation.cfg";
//systemConfig = "system/test-tracker.cfg";
};
```

2. Configure the sound parameters in 'desktop-sound.cfg': 
```
// Approx. line 100
// If you are running a sound server on the same machine as Omegalib, you should not have to make any changes.
sound:
{
	soundServerIP = "127.0.0.1";
	soundServerPort = 57120;
	soundServerVolume = 0;
	
	volumeScale = 0.5;
	
	// Remember these paths are appended to the root sound directory specified by the sound server
	showMenuSound = "menu_sounds/menu_load.wav";
	hideMenuSound = "menu_sounds/menu_closed.wav";
	selectMenuSound = "menu_sounds/menu_select.wav";
	scrollMenuSound = "menu_sounds/menu_scroll.wav";

	menuSoundVolume = 0.2;	// 0.0 to 1.0
	menuSoundWidth = 2.0;	// 1 to 20
	menuSoundMix = 0.0;	// 0.0 to 1.0
	menuSoundReverb = 0.0;	// 0.0 to 1.0
};
```

### Adding sounds to an Omegalib Application
 * Full documentation: [Omicron SoundAPI Reference](https://github.com/uic-evl/omicron/wiki/SoundAPIReference)

#### Placing your sound files on the CAVE2 Sound Server
Place all your sound files in the root directory of your application (i.e. with the Python file). These files will automatically be copied to the sound server based on the paths set below. This is assuming the Omicron AssetCacheServer is running on the sound server machine.


Otherwise just manually place your sound files in the sound server directory.

CAVE2 Example:
```
// My application directory:
mySoundApp.py
bgmusic.wav
beep.wav

// If my sound setup in myApp.py looks like:
env.setAssetDirectory("myApp");
s_sound = env.loadSoundFromFile("beep", "beep.wav");
s_music = env.loadSoundFromFile("music", "/music/bgmusic.wav");

// The files will be copied to the sound server (assuming the server root directory is /Users/evldemo/sounds/):
/Users/evldemo/sounds/myApp/beep.wav
/Users/evldemo/sounds/myApp/music/bgmusic.wav
```

Local Windows sound server example:
```
// If my sound setup in myApp.py looks like:
env.setAssetDirectory("myApp");
s_sound = env.loadSoundFromFile("beep", "beep.wav");
s_music = env.loadSoundFromFile("music", "/music/bgmusic.wav");

// The files should be copied to the sound server (assuming the server root directory is C:/SoundServer/sounds/):
C:/SoundServer/sounds/myApp/beep.wav
C:/SoundServer/sounds/myApp/music/bgmusic.wav
```

All sound effects should be mono .wav files. Background music files using playStereo() can be stereo .wav files.

#### Python example
```python
# Get the sound environment
env = getSoundEnvironment()

# If this is not set, you will have to set an absolute path below
# Note: The CAVE2 Audio Server assumes sound are in '/Users/evldemo/sounds/'
# and will append that file path to any additional paths
# All file path here are for the sound server!
env.setAssetDirectory("myApp");

# Using s_ to denote a sound object verses a sound instance (si_)
# This effectively looks for '/Users/demo/sounds/myApp/beep.wav'
s_sound = env.loadSoundFromFile("beep", "beep.wav");

# This effectively looks for '/Users/demo/sounds/myApp/music/bgmusic.wav'
s_music = env.loadSoundFromFile("music", "/music/bgmusic.wav");

# Here we could replace the default menu sounds specified in the Omegalib configuration file for our application 
env.loadSoundFromFile("showMenuSound", "/my_menu/show.wav");
env.loadSoundFromFile("hideMenuSound", "/my_menu/hide.wav");
env.loadSoundFromFile("selectMenuSound", "/my_menu/select.wav");
env.loadSoundFromFile("scrollMenuSound", "/my_menu/scroll.wav");

# Play some background music at startup
# playStereo() is for ambient music and plays in a fixed left/right channel configuration
si_music = SoundInstance(s_music)

si_music.setVolume(0.5)
si_music.setLoop(True)
si_music.playStereo()

def onEvent():
	global playStopLight
	global moveVector
	
	e = getEvent()
	if(e.getServiceType() == ServiceType.Wand):
		
		if(e.isButtonDown( EventFlags.ButtonLeft )):
			si_sound = SoundInstance(s_sound)
			
			# Place the sound at the wand position
			si_sound.setPosition( e.getPosition() )
			
			# We could also set other sound parameters before playing
			si_sound.setVolume(0.7)
			si_sound.setRoomSize(0.5)
			
			si_sound.play()
			
# Register our event function with Omegalib
setEventFunction(onEvent)
```