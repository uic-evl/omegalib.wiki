> **Last revision:** ver. 1.1 - 21 August 2013

This page introduces the Omicron SoundAPI which is integrated into Omegalib to provide audio feedback for applications. Some of the features of the SoundAPI are:

 * Playing mono .wav files from a location in virtual space and localizing the audio across a speaker array
 * Playing stereo .wav files as a 2-channel background audio track
 * Modifying the attributes of the sound during runtime such as looping, volume, pitch, fading, and adding reverb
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

### Setting up the Asset Cache Server to automatically transfer sound files

Omicron's AssetCacheService allows the transfer of assets from an Omicron/Omegalib application to a target machine running an AssetCacheServer - in this case to the CAVE2 sound server. If you are running a local sound server for desktop development, it may be easier to copy the files manually to you sound server directory as this currently requires building Omicron from source.

If you are connecting to the CAVE2 audio server, this setup has been done for you.

 1. WIP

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
Using the Omicron AssetCacheManager, sound files in Omegalib can be automatically copied from your application folder to the CAVE2 audio server. This requires the AssetCacheServer to be running on the sound server. Otherwise you will have to manually place your sound files on the sound server directory.

Using the soundExample project:
```
soundExamples.py
laser.wav
/music/spaceExplorers.wav
/my_menu/hide.wav
/my_menu/show.wav
/my_menu/select.wav
/my_menu/scroll.wav
```

Since soundExamples.py uses the follow code to load the sounds:
```python
env.setAssetDirectory("soundExamples"); # Suggestion: Use you application name

s_laser = env.loadSoundFromFile("laser", "laser.wav");
s_music = env.loadSoundFromFile("music", "/music/spaceExplorers.wav");

env.loadSoundFromFile("showMenuSound", "/my_menu/show.wav");
env.loadSoundFromFile("hideMenuSound", "/my_menu/hide.wav");
env.loadSoundFromFile("selectMenuSound", "/my_menu/select.wav");
env.loadSoundFromFile("scrollMenuSound", "/my_menu/scroll.wav");
```

The sound files will be copied to the following location on the CAVE2 audio server:
```
/Users/evldemo/sounds/soundExamples/music/spaceExplorers.wav
/Users/evldemo/sounds/soundExamples/my_menu/hide.wav
/Users/evldemo/sounds/soundExamples/my_menu/show.wav
/Users/evldemo/sounds/soundExamples/my_menu/select.wav
/Users/evldemo/sounds/soundExamples/my_menu/scroll.wav
```

All sound effects should be mono .wav files. Background music files using playStereo() can be stereo .wav files.

#### Python example
```python
// WIP
```