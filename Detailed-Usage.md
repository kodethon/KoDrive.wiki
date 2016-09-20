## Receiving/Sharing Directories in Detail
_**CAUTION**: If you decide to skip this section, please continue on to the Conflicts section._

_**Note**: 'Sharer' refers to the person that is sharing their directory and 'receiver' refers to the person that the 'sharer' is sharing their directory with._

First, the receiver(s) need to supply their system key(s) to the sharer with:
```sh
$ kodrive sys key
```

The sharer then:

1. Adds the directory to be shared with ```kodrive add <PATH>```
  ```sh
  $ kodrive dir add <PATH>
  $ kodrive ls
  ```

  * _**Note**: ```kodrive ls``` is optional and can be used before and/or after adding and freeing directories to verify._
2. Authorizes a receiver to that directory (```-a``` stands for ```--add```).
  ```sh
  $ kodrive dir auth -a <RECEIVER-SYSTEM-KEY> <PATH>
  $ kodrive dir auth -l
  ```

  * _**Note**: ```kodrive dir auth -l``` is optional and can be used before and after de/authorizing devices to see who has access to which directories._
3. Gets the key which the receiver will need to link.

  ```sh
  $ kodrive dir key <PATH>
  ```

Running ```kodrive key <PATH>``` will return the directory's key, which needs to be passed to the receiver(s).

_**Note**: When there are multiple receivers, the sharer will need to authorize each receiver and supply them with the key._


The receiver(s) then link to the sharer **in the directory** where they would like to save the files:

_**CAUTION**: linking will merge the 2 directories so that the sharer and receiver will have access to **everything in BOTH** directories. This can lead to the sharing of sensitive data as well as conflicts if there are files with the same name. It is recommended for a receiver to link while in an empty directory. See [conflicts](https://github.com/Jvlythical/KoDrive#conflicts) for more information._

```sh
$ kodrive link <DIRECTORY-KEY>
```

Now the authorized devices have access to the directory and can add, modify and remove files. KoDrive is configured so that the daemon scans the directory for changes every 30 seconds.

To force a rescan and sync the directory immediately:
```sh
$ kodrive dir push <PATH>
```
