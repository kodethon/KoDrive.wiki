### Changing the Rescan Interval
By default, KoDrive scans each directory every 30 seconds for changes and propagates those changes to all linked directories. Decreasing the interval can lead to faster syncing, but will make KoDrive more CPU and memory intensive and vice versa. This can be problematic if syncing large directories/files on slower computers and it is advised to seek a balance.

`kodrive link -i/--interval <INTEGER> <DIRECTORY-KEY>`

Note: this will only change the interval on the device running this command and will restart KoDrive.