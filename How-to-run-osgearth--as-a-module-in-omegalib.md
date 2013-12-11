Assuming you run getOmega and you have the following directory structure:
/..../omegalib/core <- This is where you cloned from github (source)
/..../omegalib/build <- This is where omegalib got build

```shell
cd /..../omegalib/build
cmake -DMODULES="omegaOsgEarth" ../core
make -j8
```

Try to see if everything is alright:
```shell
cd ../core/modules/omegaOsgEarth/examples
orun -s chicago_flat.py
```


This is a step by step guide on how to run osgearth inside omegalib on Mac.
For troubleshooting, look at the last section.

# Note
The following guide has been written and tested for Mac OSX 10.7 and higher.

# Prerequisites
If you don't have them install the following:
* [HomeBrew](http://mxcl.github.io/homebrew/)
* [XQuartz](http://xquartz.macosforge.org/landing/)

# Step by step guide
I like to keep my code in a ~/projects directory. In this tutorial I will download all the files into ~/projects. If you are using a different directory, make sure you set up the paths correctly.

```shell
> cd ~/projects
```

## Prerequisites libraries installation
```shell
> brew install ffmpeg gdal coin jasper wget qt geos git cmake
```
## Download and compile omegalib
First we download omegalib
```shell
> git clone https://github.com/uic-evl/omegalib.git omegalib --recursive
```

If you see following message:
```shell
Cloning into 'omegalib'...
remote: Counting objects: 7313, done.
remote: Compressing objects: 100% (2774/2774), done.
remote: Total 7313 (delta 4740), reused 7064 (delta 4495)
Receiving objects: 100% (7313/7313), 308.97 MiB | 2.96 MiB/s, done.
Resolving deltas: 100% (4740/4740), done.
Checking out files: 100% (821/821), done.
Submodule 'omicron' (https://github.com/febret/omicron.git) registered for path 'omicron'
Cloning into 'omicron'...
remote: Counting objects: 1464, done.
remote: Compressing objects: 100% (654/654), done.
remote: Total 1464 (delta 809), reused 1439 (delta 784)
Receiving objects: 100% (1464/1464), 15.92 MiB | 3.02 MiB/s, done.
Resolving deltas: 100% (809/809), done.
Submodule path 'omicron': checked out '4d6ef6683bc9def42bf78cd926bfdace0f09a281'
```
then run CMake
```
> cd omegalib
> mkdir build
> cd build
> cmake ../
```

If everything is working you should see message looks like this:
```shell
-- The C compiler identification is Clang 4.2.0
-- The CXX compiler identification is Clang 4.2.0
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
CMAKE_SYSTEM_PROCESSOR: i386
-- Downloading FreeImage source...
-- [download 16% complete]
-- [download 100% complete]
-- Downloading OpenSceneGraph binary archive...
-- [download 0% complete]
-- [download 100% complete]
-- Extracting OpenSceneGraph...
-- Downloading FBX SDK binary archive...
-- [download 0% complete]
-- [download 100% complete]
-- Found OpenGL: /System/Library/Frameworks/OpenGL.framework  
SAGE_DIRECTORY not found: SAGE support DISABLED
-- Configuring done
-- Generating done
-- Build files have been written to: ~/projects/omegalib/build
```

Now using makefile that CMake generated for us to build omegalib
```shell
> make -j 12
```
## Test that omegalib has been compiled and works correctly
Run X11 or XQuartz
### Run ohello
```shell
> cd bin
> ./ohello
```
Do you see a window with a spinning cube? Congratulations! Does not work? Contact me!

## Download and compile osgearth
```shell
> cd ../../
> wget http://omegalib.googlecode.com/files/osgearth-osx.tar.gz
> tar xzvf osgearth-osx.tar.gz
```

Set up the profile correctly so it can find the osgEarth libraries and the omegalib binaries
```shell
> vi ~/.profile
```
and add these lines (watch out to set the correct paths to your omegalib and osgearth directories):

```shell
> export OSG_LIBRARY_PATH=$OSG_LIBRARY_PATH:~/projects/omegalib/osgearth-osx/lib
> export DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:~/projects/omegalib/osgearth-osx/lib:~/projects/omegalib/build/bin
> export PATH=$PATH:~/projects/omegalib/build/bin
```
# Loading an example .earth file in omegalib! (Chicago flat map)
```shell
> cd build/bin
> wget http://omegalib.googlecode.com/files/chicago_flat.py
> wget http://omegalib.googlecode.com/files/chicago_flat.earth
```

## Run it!
```shell
> orun -s chicago_flat.py
```
# Using Yahoo! maps
You can also use Yahoo! maps:
```shell
> wget http://omegalib.googlecode.com/files/chicago_yahoo.earth
```

Edit chicago_flat.py and change 
```shell
torusModel.path = "chicago_flat.earth"
```
to
```shell
torusModel.path = "chicago_yahoo.earth"
```

Run it!
```shell
> orun -s chicago_flat.py
```

# Troubleshooting
## Make Error: The source directory "~/projects/omegalib/omicron" does not appear to contain CMakeLists.txt.
If you get this error when compiling omegalib:
```shell
Make Error: The source directory "~/projects/omegalib/omicron" does not appear to contain CMakeLists.txt.
```
then:
```shell
> cd ../omicron
> git clone https://github.com/uic-evl/omicron .
> cd ../build
> make -j 12
```

## Brew install fails to compile geos
```shell
cd /usr/local/Library/Formula
vim geos.rb
   change system "./configure" line to: system "./configure", "CC=/usr/bin/clang", "CXX=/usr/bin/clang++", "--disable-debug", "--disable-dependency-tracking", "--prefix=#{prefix}"
brew install geos
```
###### Thanks Thomas!

## dyld: Library not loaded: libosgd.80.dylib error
If you are getting the following error:
```shell
dyld: Library not loaded: libosgd.80.dylib
  Referenced from: /Users/name/projects/omegalib/build/bin/orun
  Reason: image not found
Trace/BPT trap: 5
```
Check that your PATH, DYLD_LIBRARY_PATH and OSG_LIBRARY_PATH are correctly set.
###### Thanks Shi!