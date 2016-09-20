The `-R/--remove` option is very powerful. If a directory is being shared across multiple devices, the user sharing their directory can deauthorize a device while still synchronizing with the other devices. The deauthorized device will no longer receive updates.

This implicitly deauthorizes the current working directory. To avoid changing directories, the [-p/--path](https://github.com/jvlythical/kodrive/wiki/auth-path) option can be used simultaneously. 

Usage: `kodrive auth -R <DIRECTORY-KEY>`