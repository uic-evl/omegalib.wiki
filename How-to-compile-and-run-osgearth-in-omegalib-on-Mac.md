# Compiling and running osgearth in omegalib on Mac
This is a step by step guide on how to compile and run osgearth inside omegalib on Mac.
In this guide we will download and compile the following:
* OpenSceneGraph 3.0.1
* omegalib
* osgearth

Under a normal omegalib installation, the compilation of OpenSceneGraph is not needed. Osgearth though needs to be compiled against OpenSceneGraph and the binaries that omegalib uses do not have all the libraries that are needed by osgearth.

# Note
The following guide has been written for Mac OSX 10.7. It should work on Mac OSX 10.8 as well. Let me know if it does not!

# Prerequisites
If you don't have them install the following:
* [HomeBrew](http://mxcl.github.io/homebrew/)
* [XQuartz](http://xquartz.macosforge.org/landing/)

# Step by step guide
I keep my code under ~/projects. Create a directory where you will put OpenSceneGraph, omegalib and osgearth and go into that directory.

## Prerequisites libraries installation
```shell
> brew install ffmpeg gdal coin jasper wget
> wget -U 'Mozilla/5.0 (X11; U; Linux i686; en-US; rv:1.8.1.6) Gecko/20070802 SeaMonkey/1.1.4' http://www.vmateevitsi.com/omega/OpenSceneGraph-3.0.1.tar.gz
> tar xzvf OpenSceneGraph-3.0.1.tar.gz
> cd OpenSceneGraph-3.0.1
> mkdir build
> cd ../
```

## Download omegalib and preconfigure
```shell
> git clone https://github.com/febret/omegalib.git omegalib --recursive
> cd omegalib
> mdkir build
> cd build
> cmake -DOMEGA_USE_EXTERNAL_OSG=ON -DOMEGA_EXTERNAL_OSG_BINARY_PATH=../../OpenSceneGraph-3.0.1/build -DOMEGA_EXTERNAL_OSG_SOURCE_PATH=../../OpenSceneGraph-3.0.1 ../
```
After this step, you will get some errors here, that is OK! The reason why we are running this command is that the fbx plugin gets decompressed, that is needed by OpenSceneGraph!

## Now compile OpenSceneGraph
```shell
> cd ../../OpenSceneGraph-3.0.1/build
> cmake -DFBX_INCLUDE_DIR=../../omegalib/build/fbxsdk_macosx/include -DFBX_LIBRARY=../../omegalib/build/fbxsdk_macosx/lib/gcc4/ub/libfbxsdk-2012.2.dylib -DFBX_LIBRARY_DEBUG=../../omegalib/build/fbxsdk_macosx/lib/gcc4/ub/libfbxsdk-2012.2d.dylib -DFFMPEG_LIBAVCODEC_INCLUDE_DIRS=/usr/local/Cellar/ffmpeg/0.8.4/include -DFFMPEG_LIBAVCODEC_LIBRARIES=/usr/local/Cellar/ffmpeg/0.8.4/lib/libavcodec.dylib -DFFMPEG_LIBAVDEVICE_INCLUDE_DIR=/usr/local/Cellar/ffmpeg/0.8.4/include -DFFMPEG_LIBAVDEVICE_LIBRARIES=/usr/local/Cellar/ffmpeg/0.8.4/lib/libavdevice.dylib -DFFMPEG_LIBAVFORMAT_INCLUDE_DIR=/usr/local/Cellar/ffmpeg/0.8.4/include -DFFMPEG_LIBAVFORMAT_LIBRARIES=/usr/local/Cellar/ffmpeg/0.8.4/lib/libavformat.dylib -DFFMPEG_LIBAVUTIL_INCLUDE_DIRS=/usr/local/Cellar/ffmpeg/0.8.4/include -DFFMPEG_LIBAVUTIL_LIBRARIES=/usr/local/Cellar/ffmpeg/0.8.4/lib/libavutil.dylib -DFFMPEG_LIBSWSCALE_INCLUDE_DIRS=/usr/local/Cellar/ffmpeg/0.8.4/include -DFFMPEG_LIBSWSCALE_LIBRARIES=/usr/local/Cellar/ffmpeg/0.8.4/lib/libswscale.dylib -DGDAL_INCLUDE_DIR=/usr/local/Cellar/gdal/1.9.2/include -DGDAL_LIBRARY=/usr/local/Cellar/gdal/1.9.2/lib/libgdal.dylib -DINVENTOR_INCLUDE_DIR=/usr/local/Cellar/coin/3.1.3/include -DINVENTOR_LIBRARY_RELEASE=/usr/local/Cellar/coin/3.1.3/lib/libCoin.dylib -DJASPER_INCLUDE_DIR=/usr/local/Cellar/jasper/1.900.1/include -DJASPER_LIBRARY=/usr/local/Cellar/jasper/1.900.1/lib/libjasper.dylib -DJASPER_LIBRARY_DEBUG=/usr/local/Cellar/jasper/1.900.1/lib/libjasper.dylib -DOSG_WINDOWING_SYSTEM=X11 -DCMAKE_BUILD_TYPE=Debug ../
> make -j 12
> cp -R include/* ../include/
```

## Compile Omegalib
```shell
> cd ../../omegalib/build
> cmake -DOMEGA_USE_EXTERNAL_OSG=ON -DOMEGA_EXTERNAL_OSG_BINARY_PATH=../../OpenSceneGraph-3.0.1/build -DOMEGA_EXTERNAL_OSG_SOURCE_PATH=../../OpenSceneGraph-3.0.1 ../
> make -j 12
```

If you get this error:
```shell
Make Error: The source directory "~/projects/omegalib/omicron" does not appear to contain CMakeLists.txt.
```
then do the following:
```shell
> cd ../omicron
> git clone https://github.com/febret/omicron .
> cd ../build
> make -j 12
```

## Test that omegalib and OpenSceneGraph have been compiled and work correctly
Run X11 or XQuartz
### Run ohello
```shell
> cd bin
> ./ohello
```
Do you see a window with a spinning cube? Congratulations! omegalib is now running with your own custom OpenSceneGraph binary! Does not work? Contact me!

## Compile the release version of OpenSceneGraph
```shell
> cd ../../../OpenSceneGraph-3.0.1/build
> cmake -DFBX_INCLUDE_DIR=../../omegalib/build/fbxsdk_macosx/include -DFBX_LIBRARY=../../omegalib/build/fbxsdk_macosx/lib/gcc4/ub/libfbxsdk-2012.2.dylib -DFBX_LIBRARY_DEBUG=../../omegalib/build/fbxsdk_macosx/lib/gcc4/ub/libfbxsdk-2012.2d.dylib -DFFMPEG_LIBAVCODEC_INCLUDE_DIRS=/usr/local/Cellar/ffmpeg/0.8.4/include -DFFMPEG_LIBAVCODEC_LIBRARIES=/usr/local/Cellar/ffmpeg/0.8.4/lib/libavcodec.dylib -DFFMPEG_LIBAVDEVICE_INCLUDE_DIR=/usr/local/Cellar/ffmpeg/0.8.4/include -DFFMPEG_LIBAVDEVICE_LIBRARIES=/usr/local/Cellar/ffmpeg/0.8.4/lib/libavdevice.dylib -DFFMPEG_LIBAVFORMAT_INCLUDE_DIR=/usr/local/Cellar/ffmpeg/0.8.4/include -DFFMPEG_LIBAVFORMAT_LIBRARIES=/usr/local/Cellar/ffmpeg/0.8.4/lib/libavformat.dylib -DFFMPEG_LIBAVUTIL_INCLUDE_DIRS=/usr/local/Cellar/ffmpeg/0.8.4/include -DFFMPEG_LIBAVUTIL_LIBRARIES=/usr/local/Cellar/ffmpeg/0.8.4/lib/libavutil.dylib -DFFMPEG_LIBSWSCALE_INCLUDE_DIRS=/usr/local/Cellar/ffmpeg/0.8.4/include -DFFMPEG_LIBSWSCALE_LIBRARIES=/usr/local/Cellar/ffmpeg/0.8.4/lib/libswscale.dylib -DGDAL_INCLUDE_DIR=/usr/local/Cellar/gdal/1.9.2/include -DGDAL_LIBRARY=/usr/local/Cellar/gdal/1.9.2/lib/libgdal.dylib -DINVENTOR_INCLUDE_DIR=/usr/local/Cellar/coin/3.1.3/include -DINVENTOR_LIBRARY_RELEASE=/usr/local/Cellar/coin/3.1.3/lib/libCoin.dylib -DJASPER_INCLUDE_DIR=/usr/local/Cellar/jasper/1.900.1/include -DJASPER_LIBRARY=/usr/local/Cellar/jasper/1.900.1/lib/libjasper.dylib -DJASPER_LIBRARY_DEBUG=/usr/local/Cellar/jasper/1.900.1/lib/libjasper.dylib -DOSG_WINDOWING_SYSTEM=X11 -DCMAKE_BUILD_TYPE=Release ../
> make -j 12
```

## Compile osgearth
```shell
> cd ../../
> git clone https://github.com/gwaldron/osgearth.git osgearth
> cd osgearth
> mkdir build
> cd build
> cmake -DOSG_DIR=../../OpenSceneGraph-3.0.1/build -DGDAL_INCLUDE_DIR=/usr/local/Cellar/gdal/1.9.2/include -DGDAL_LIBRARY=/usr/local/Cellar/gdal/1.9.2/lib/libgdal.dylib -DOSG_INCLUDE_DIR=../../OpenSceneGraph-3.0.1/include -DCMAKE_BUILD_TYPE=Debug ../
> make -j 12
```

Set the environmental variables with the right paths:
```shell
> export OSG_LIBRARY_PATH=~/projects/osgearth/build/lib
> export OSG_FILE_PATH=~/projects/osgearth/data
```

You probably want to add this lines in your ~/.profile

# Loading an example .earth file in omegalib! (Chicago flat map)
Download the following
* [omegalib python script](http://www.vmateevitsi.com/omega/chicago_flat.py)
* [osgearth configuration file](http://www.vmateevitsi.com/omega/chicago_flat.earth)

## Run it!
~/projects/omegalib/build/bin/orun -s chicago_flat.py

