**JitCnC** stands for "Jitsi Command-and-Control".

## features

It implements **client-side remote control and automation** for a Jitsi client, and runs as a **browser page**.

The project is based on the [Jitsi IFrame Api](https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-iframe) and implements the following features:

* **remote control**: when enabled, allows other jitcnc users to send commands to another jitcnc session
* **local web requests**: make web requests to a specific web server running on `localhost`
* **auto-unmute:**: unmutes muted local video/audio after a specific time has elapsed
* **auto-idle**: mutes local video/audio after a specific time has elapsed with no other participants; this feature optionally sends idle status as a local web request so that additional system action can be taken (e.g. turning screen off, etc)
* **auto-reconnect**: when kicked or disconnected, the page will attempt to rejoin the room unattended

## use cases

* setting a **"permanent" site-based video conference**, useful due to restricted movement orders (and/or lockdowns) as a result of the on-going (at time of writing) COVID-19 pandemic
* as a base for a **telepresence robot**, by communicating with a [local web server](https://github.com/jitcnc/localrpc-flask), which then interacts with other local devices such as sensors and servos

## components

all components can be forked and expanded upon to suit requirements...

* **[jitcnc](https://github.com/jitcnc/jitcnc.github.io)**: **the web page is the application** - just [open it a browser](https://jitcnc.github.io/), configure the settings as needed, and you're good to go!
* [localrpc-flask](https://github.com/jitcnc/localrpc-flask): a reference implementation of a python3 flask-based web-server that can receive requests from the locally-running instance of **jitcnc**. it implements some basic functionality:
  * when **jitcnc** is idling and running on a pi, it shuts down the screen via [vcgencmd](https://www.raspberrypi.org/documentation/raspbian/applications/vcgencmd.md) 
  * it responds to remote `status` queries from another jitcnc client with system info such as network name, ip, temperature, memory, and so on

## tested on

* chrome 84+ running on windows 10
* chromium browser on raspberry pi os (aug 2020) on pi4 (4gb) and pi3
* chrome on pixel 3a







 

