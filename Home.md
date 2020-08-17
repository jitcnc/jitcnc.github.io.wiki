**JitCnC** stands for **Jitsi Command-and-Control**, pronounced *jit-c-and-c*

## features

It implements **remote control and automation** for a [Jitsi](http://meet.jit.si/) client, and runs as a **browser page**.

The project is based on the [Jitsi IFrame Api](https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-iframe) and implements the following features:

* **remote control**: when enabled, allows other **jitcnc** users to send commands to another **jitcnc** session
* **local web requests**: make web requests to a specific web server running on `localhost`
* **auto-unmute:**: unmutes muted local video/audio after a specific time has elapsed
* **auto-idle**: mutes local video/audio after a specific time has elapsed with no other participants; this feature optionally sends idle status as a local web request so that additional system action can be taken (e.g. turning screen off, etc)
* **bubble notifications**: showing latest user chats and status without any need for local user interaction
* **auto-reconnect**: when kicked or disconnected, the page will attempt to rejoin the room unattended

**Disclaimer: This project is not affiliated with or endorsed by Jitsi Meet and any entities associated with it.**

## usage

* clients/peers do not have to run an instance of **jitcnc**
* to remote control another **jitcnc** instance, that instance must have **allow remote** enabled
  1. tap/click the **Jit-CnC** title to toggle the remote control panel
  2. select the name of the client to control - it will be coloured with a green background to indicate it is running a **jitcnc** instance
  3. tap/click the appropriate command button for that client
  4. any response from the remote instance will be displayed as a bubble notification
* to activate **auto-unmute**, the instance must also have **allow remote** enabled
  * **auto-unmute** will only unmute audio/video if there are other participants
* to activate **auto-idle**, the instance must also have **allow remote** enabled
  * **auto-idle** only triggers when there are no other participants for at least the configured amount of seconds; subsequently any user that joins the room will automatically deactivate idle mode
  * when a new user joins, the amount of time before the audio and video is unmuted is based on the number of seconds configured for **auto-unmute**
  * `idling` status is also sent to the configured **port number**
    * for raspberry pi devices running the [localrpc-flask](https://github.com/jitcnc/localrpc-flask) reference server on the same port, this would also toggle the display on/off appropriately
* **auto-reconnect** only works when **both auto-idle and remote control is enabled**, the amount of time before a reload takes place is based on **auto-idle**


### use cases

* setting a **"permanent" site-based video conference**, useful due to restricted movement orders (and/or lockdowns) as a result of the on-going (at time of writing) COVID-19 pandemic
* as a base for a **telepresence robot**, by communicating with a [local web server](https://github.com/jitcnc/localrpc-flask), which then interacts with other local devices such as sensors and servos

## unattended configuration

the frame can be configured locally via the page itself, or via parameters supplied via url - example:

```
https://jitcnc.github.io/?roomName=RandomTestRoom&autoUnmuteSeconds=10&acceptRemoteCommands=1
OR
https://jitcnc.github.io/#RandomTestRoom?autoUnmuteSeconds=10&acceptRemoteCommands=1
```

### url parameters

* `roomName`: mandatory `string`, jitsi room to create/join
* `acceptRemoteCommands`: optional `int`, allow remote control (`1`) or not (`0`)
* `autoUnmuteSeconds`: optional `int`, wait for N secs before unmuting audio/video, `-1` to disable
* `idleSeconds`: optional `int`, wait N secs before idling; reloading (on disconnect), `-1` to disable
* `hideBottomPanel`: optional `int`, initially, show remote control panel (`1`) or hide (`0`)
* `portNumber`: optional `int`, port of [compatible local rpc server](https://github.com/jitcnc/localrpc-flask), `-1` to disable

## development

### components

all components can be forked and expanded upon to suit requirements...

* **[jitcnc](https://github.com/jitcnc/jitcnc.github.io)**: **the web page is the application** - just [open it a browser](https://jitcnc.github.io/), configure the settings as needed, and you're good to go!
* [localrpc-flask](https://github.com/jitcnc/localrpc-flask): a reference implementation of a python3 flask-based web-server that can receive requests from the locally-running instance of **jitcnc**. it implements some basic functionality:
  * binds to `127.0.0.1`, so that only requests from localhost will be entertained for security reasons
  * when **jitcnc** is idling and running on a pi, it shuts down the screen via [vcgencmd](https://www.raspberrypi.org/documentation/raspbian/applications/vcgencmd.md) 
  * it responds to remote `status` queries from another **jitcnc** client with system info such as network name, ip, temperature, memory, and so on
  * basic inter-platform (windows, linux, mac) compatibility to facilitate easier development

### tested on

* chrome 84+ running on windows 10
* chromium browser on raspberry pi os (aug 2020) on pi4 (4gb) and pi3
* chrome on pixel 3a
