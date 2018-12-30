# RTOC - Remote control over TCP

RTOC is suitable for embedded systems because you can remotely access a RTOC instance.

## Server setup

It is possible to start RTOC without GUI (TCP server only) by running `python3 -m RTOC -s`.

Thus RTOC requires less system resources and can be run without problems on a RaspberryPi.

## Client setup

The connection of a client to the RTOC server is done with the plugin 'NetWoRTOC'. 

It is recommended to start the remote client directly from the console. The IP/hostname of the RTOC server must be known: `python3 -m RTOC -r IP-ADDRESS`.

NetWoRTOC can also be started normally via the device list in RTOC.

NetWoRTOC-GUI provides four areas:

1. Connection settings
   - set RTOC server address and port
   - Find RTOC server in network (this will take some time)
   - Connect: If the RTOC-Server is password-protected, you're forced to enter a password and retry to connect
2. Signal overview with streaming options
   - Selection of the signals to be displayed
   - Setting the refresh rate
   - RTOC Server Change recording duration
   - Stream or one-time send button
   - Right click on signal to delete signal
3. Device overview
   - Start/Stop of the devices by clicking the buttons
4. Device parameters and functions
   - With a click on the parameter/function you can change/execute them.