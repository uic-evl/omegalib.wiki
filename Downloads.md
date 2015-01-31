## Omegalib Binaries ##

Currently, precompiled versions of omegalib are available for windows only. You 
can compile your own version of omegalib on linux or osx following the 
instructions in [[build from source | Building]]
	
### Binary Releases ###
Binary releases are ready-to-use snapshots of fairly stable versions of omegalib 
that have been released in the past. They can be used to quickly evaluate omegalib 
on a system, but they are released sparingly. If you want the full feature set 
of omegalib in an up-to-date version, [[build from source | Building]].

The latest binary release is **version 6.1**
- [Download Zip](https://github.com/febret/omegalib-windows/archive/v6.1.zip) 

Past releases
- **v6.0** [Download Zip](https://github.com/uic-evl/omegalib-windows/archive/v6.0.zip)
- **v5.3** [Download Zip](https://github.com/uic-evl/omegalib-windows/archive/v5.3.zip)
- **v5.2** [Download Zip](https://github.com/uic-evl/omegalib-windows/archive/v5.2.zip)
- **v5.1.1** [Download Zip](https://github.com/uic-evl/omegalib-windows/archive/v5.1.1.zip)
- **v5.0** [Download Zip](https://github.com/uic-evl/omegalib-windows/archive/v5.0.zip)
- **v4.3.1** [Download Zip](https://github.com/uic-evl/omegalib-windows/archive/v4.3.1.zip)
- **v4.2.4** [Download Zip](https://github.com/uic-evl/omegalib-windows/archive/v4.2.4.zip)
- **v4.1.1** [Download Zip](https://github.com/uic-evl/omegalib-windows/archive/v4.1.1.zip)
- **v4.0.6** [Download Zip](https://github.com/uic-evl/omegalib-windows/archive/v4.0.6.zip)

### Note on Windows 8 ###
omegalib will work fine on Windows 8 systems without enabling compatibility mode. 
If you get a `0xc000007b` startup error when you launch orun, you may have to 
install an old version of the .Net framework (2.x) on your machine.

### The `OMEGA_HOME` environment variable ###
After downloading and extracting omegalib, you will probably want to create a 
new environment variable called `OMEGA_HOME`, and point it to the extraction 
directory. Omegalib uses this directory to find data, modules and other omegalib 
components. If you plan to launch applications directly from this directory, 
creating the environment variable is not needed, but won't hurt.

On windows, you also want to add the extracted directory bin folder to your `PATH`, 
or external omegalib applications will not be able to find the omegalib dlls.

