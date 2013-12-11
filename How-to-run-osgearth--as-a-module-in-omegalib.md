# Prerequisites
* [HomeBrew](http://mxcl.github.io/homebrew/)

```shell
brew install boost pcre
```

# Enabling and building osgEarth
Assuming you run getOmega and you have the following directory structure:
```shell
/..../omegalib/core       <- This is where you cloned from github (source)
/..../omegalib/build      <- This is where omegalib got build
```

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