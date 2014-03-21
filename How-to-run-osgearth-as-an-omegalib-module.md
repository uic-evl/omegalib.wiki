## Prerequisites
### Windows
No prerequisites.

### Linux
You will need boost and pcre. Depending on your distribution and preference, install them from source or binaries.

### Mac OSX
You will need [HomeBrew](http://mxcl.github.io/homebrew/).

After HomeBrew is installed, run:
```shell
brew install boost pcre proj
```

## Enabling and building osgEarth
Assuming you run getOmega and you have the following directory structure:
```shell
/<path_to>/omegalib/core       <- This is where you cloned from github (source)
/<path_to>/omegalib/build      <- This is where omegalib got build
```

```shell
cd /<path_to>/omegalib/build
cmake -DMODULES="omegaOsgEarth" ../core
make -j8
```

Try to see if everything is alright:
```shell
cd ../core/modules/omegaOsgEarth/examples
orun -s chicago_flat.py
```