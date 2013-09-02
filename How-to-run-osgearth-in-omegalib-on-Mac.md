This is a step by step guide on how to run osgearth inside omegalib on Mac.

# Note
The following guide has been written for Mac OSX 10.7. It should work on Mac OSX 10.8 as well. Let me know if it does not!

# Prerequisites
If you don't have them install the following:
* [HomeBrew](http://mxcl.github.io/homebrew/)
* [XQuartz](http://xquartz.macosforge.org/landing/)

# Step by step guide
In this tutorial I will download all the files into ~/projects. If you are using a different directory, make sure you set up the paths correctly.

## Prerequisites libraries installation
```shell
> brew install ffmpeg gdal coin jasper wget qt geos
```
## Download and compile omegalib
```shell
> git clone https://github.com/uic-evl/omegalib.git omegalib --recursive
> cd omegalib
> mdkir build
> cd build
> cmake ../
> make -j 12
```

If you get this error:
```shell
Make Error: The source directory "~/projects/omegalib/omicron" does not appear to contain CMakeLists.txt.
```
then do the following:
```shell
> cd ../omicron
> git clone https://github.com/uic-evl/omicron .
> cd ../build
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
> cp -R osgearth-osx/lib/* build/bin/
```

Set the environmental variables with the right paths:
```shell
> export OSG_LIBRARY_PATH=~/projects/osgearth-osx/lib
```

You probably want to add this line in your ~/.profile

# Loading an example .earth file in omegalib! (Chicago flat map)
```shell
> wget http://omegalib.googlecode.com/files/chicago_flat.py
> wget http://omegalib.googlecode.com/files/chicago_flat.earth
```

## Run it!
```shell
> ~/projects/omegalib/build/bin/orun -s chicago_flat.py
```
if it returns error message like following:
```shell
dyld: Library not loaded: libosgd.80.dylib
  Referenced from: /Users/name/projects/omegalib/build/bin/orun
  Reason: image not found
Trace/BPT trap: 5
```
try following commands:
```shell
> cd ~/projects/omegalib/build/bin
> ./orun -s ../../chicago_flat.py
```

# Using Yahoo! maps
You can also use Yahoo! maps:
```shell
> wget http://omegalib.googlecode.com/files/chicago_yahoo.earth
```

Edit chicago_flat.py and change 
```shell
orusModel.path = "chicago_flat.earth"
```
to
```shell
orusModel.path = "chicago_yahoo.earth"
```

Run it!
```shell
> ~/projects/omegalib/build/bin/orun -s chicago_flat.py
```