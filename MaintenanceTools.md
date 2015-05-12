The Maintenance tools are a set of CMake scripts used to download, configure
and build omegalib and its modules. They are designed to simplify repetitive
or error-prone operations.

This document lists all currently available maintenance tools and information
on their usage.

All tool command lines are in the form
```
omega <command>[.subcommand] [target] [option]
```
Where
- `command` is the main command to execute 
- `subcommand` is an optional specifier for the main command
- `target` is either a local directory containing an omegalib version or the name
of a remote branch (depending on the command)
- `option` is an optional argument supported by some commands.

You can type the name of a command without any arguments to get help about that 
command.

## get ##
**SYNTAX:** `omega get [local-dir:]<version> <modules> [vs12]`
Downloads and builds omegalib and optional modules

**ARGUMENTS:**
- `local-dir` (optional): name of local installation directory. default value is the version name.
- `version`: name of the omegalib version to download. Use master to download the latest version.
- `modules`: a list of optional modules to install with omegalib modules are separated by ; with no space between them. Use 'common-modules' to install a set of commonly used omegalib modules. Use 'plain' to skip module installation.
- vs12 (Windows only): force generating a Visual Studio 2012. solution. If not present, build defaults to Visual Studio 2013.
    message("EXAMPLE: omega get master common-modules")
## build ##
**SYNTAX:** `omega build <local-dir> [debug]`
Builds a local omegalib copy

**ARGUMENTS:**
- `local-dir`: name of local installation directory")
- `debug` (optional): if specified, build in debug mode")

**EXAMPLE:** `omega build master debug`

## 



