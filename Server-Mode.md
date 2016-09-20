By default, all daemons are in client mode.
For normal use cases, use **_Client-Client_** synchronization described in the [Getting Started](https://github.com/jvlythical/kodrive/wiki/Getting-Started) section. Server mode can be advantageous for quick sharing and syncing from a single device such as a secure server, but can be dangerous if misused. Note that **_Server-Client_** connections will not work if the device in Server mode does not allow direct or open connections.

_**CAUTION**: **Server-Client** connections can be unsecure and can lead to potential security risks if used improperly._

To switch into server mode:
```sh
$ kodrive sys start -s
```

To switch back into client mode:
```sh
$ kodrive sys start -c
```

To see the KoDrive status and which mode it is currently in:
```sh
$ kodrive sys info
```