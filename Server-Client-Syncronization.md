#### Synchronizing as Server-Client

The server (in Server mode) does:
```sh
$ kodrive dir add <PATH>
$ kodrive dir key <PATH>
```

The client(s) (in Client mode) run:
```sh
$ kodrive link <KEY>
```
with the key given by the server.

<p align="center">
  <img src="https://github.com/Jvlythical/KoDrive/blob/master/static/images/server-client.png" alt="Server-Client"/>
</p>
<p align="center">
    <b>Figure 2.</b> An illustration of the above process.
</p>

#### Stopping Synchronization as Server-Client
For both the sharer and the receivers:
```sh
$ kodrive dir free <PATH>
```