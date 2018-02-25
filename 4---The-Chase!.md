# The Chase! (Or, what you need to do before/during a balloon launch)

This page is not intended to be a guide on how to launch a high-altitude weather balloon! Hopefully if you've come this far, you're in one of two situations:
 * You're looking at chasing a radiosonde launch, or maybe help out with tracking someone else's balloon launch.
 * You're launching your own high-altitude balloon, have tested your balloon payloads, and are well abreast of all relevant regulations relating to balloon launches!

Dave Ackerman's ['High Altitude Ballooning, From the Ground Up (and back again!)'](http://www.daveakerman.com/?p=1732) blog post is an excellent guide to all things ballooning, and is well worth a read.

So, here are a few points on how to best make use of OziPlotter and the mapping systems.

## Chase-Car Equipment
You will need at least the following equipment in your balloon chase car:

 * 3G/4G Modem (either a dedicated modem, or phone tethering) - While OziExplorer does allow you to use saved topographical maps, it's often more useful to be able to switch to [Internet Maps](http://www.oziexplorer3.com/eng/osm.html) (i.e. Google Satellite) when getting closer towards landing, hence a reliable internet connection is advised. If you think you're going to be going on the fringes of mobile phone coverage, then get and use an external antenna.
 * A laptop computer. Make sure that either the batteries will last, or you have some way of charging it!
 * A Radio receiver. This could be:
   * Some kind of SSB radio, to [receive RTTY telemetry using dl-fldigi](http://ukhas.org.uk/guides:tracking_guide).
   * A Raspberry Pi + RTLSDR, running [radiosonde_auto_rx](https://github.com/projecthorus/radiosonde_auto_rx/wiki) (This will need to be on the same network as the laptop computer!)
   * Some form of LoRa receiver, either using Dave's [LoRa Gateway](http://www.daveakerman.com/?p=1719) or the Project Horus [LoRaUDPServer](https://github.com/projecthorus/horus_utils/wiki#loraudpserver). 
* Antenna - For most balloon chases a simple 1/4-wave monopole on a mag-mount is sufficient. If you are far away from the payload when it lands it helps to have a higher gain antenna to switch in to get better signal. I use a [Diamond CR-77](http://www.strictlyham.com.au/diamond-cr-77) for most of the chase, and switch to a [NR-770HB](http://www.strictlyham.com.au/diamond-nr-770hb) if I need more gain. 
* A GPS receiver of some sort, so you can see your own position in OziExplorer. There's some information on how to set up a GPS with OziExplorer [available here](http://www.oziexplorer3.com/eng/faq_gps.html).

## Before the Launch Day
Test everything as much as possible! As a very non-exhaustive list:
 * Make sure telemetry payloads and radio receivers work as expected. 
   * Can you receive your payload's signal from further away than just across the room? Take it for a drive and see what range you get! 
 * If you're chasing a radiosonde, run a radiosonde_auto_rx station for a few days from home to make sure it can receive signals.
 * Does your 3G/4G modem work? Do you have enough data quota?
 * Check all the data-flows work as expected - can you receive telemetry from a RTTY/LoRA/Radiosonde payload and have a position end up on the map?
 * Can you download wind data for your area with [WindGrabber](https://github.com/projecthorus/oziplotter/wiki/2---Configuration#windgrabberbat), and do you see flight path predictions show up on the map? 

I would also strongly suggest having a look at some of the ['sidecar' utilities](https://github.com/projecthorus/horus_utils/wiki#sidecar-applications) available from the [horus_utils](https://github.com/projecthorus/horus_utils/wiki) repository. In particular:
  * ChaseTracker - To plot your chase-cars position onto the HabHub tracker map - this lets those watching from home know where you are, and join in on the fun! You may need to use software like [Franson GPSGate](http://gpsgate.com/products/gpsgate_client) to split a single GPS between OziExplorer and ChaseTracker.
  * 'SummaryGUI' - for displaying a quick-look view of payload statistics (altitude, speed, ascent rate). If you're running ChaseTracker, this display will also show you the position of the payload relative to the car - it lets you know where to look!
For SummaryGUI to work, you need a source of 'Payload Summary' packets. [OziMux](https://github.com/projecthorus/horus_utils/wiki#data-selection---ozimux) can produce these, as can radiosonde_auto_rx, with the right [configuration settings](https://github.com/projecthorus/radiosonde_auto_rx/wiki/Configuration-Settings#payload-summary-output). 

## On the Launch Day (Before Launch!)
 * Download the latest wind data using WindGrabber
 * Configure oziplotter.conf with the particulars for your flight, including:
   * Target [Ascent Rate](http://habhub.org/calc/)
   * Expected [Burst Altitude](http://habhub.org/calc/)
   * Expected Descent Rate (Calculator for this at the bottom of [this page](http://www.randomengineering.co.uk/Random_Aerospace/Parachutes.html).)
 * Check all your payloads are working before launch! Do they have GPS lock? Are they reporting a sensible position? If they report battery voltage, is it as expected? 
 * Fire up your receiver software, and OziPlotter - make sure data is appearing on the map!

## After Launch - Chasing the balloon
With OziPlotter up and running, you should be looking at a map similar to the following:

![OziPlotter in action](https://github.com/projecthorus/oziplotter/raw/master/doc/images/oziplotter_example.jpg)

* The red arrows shows where you are (based on GPS), and the direction you are driving.
* The green line shows where the payload has been, and the 'Payload' marker shows where the payload is right now.
* The orange line shows the payload's predicted flight path, based on the data you have entered. Parameters like the ascent and descent rate will be updated based on what the payload is actually doing.
* The red line shows where the payload will go if the balloon bursts (or is cut away!) *right now*. Useful to know if you have a remotely controllable cutdown device!
* At the bottom right of the screen, the SummaryGUI application is shown. If the 'Payload Data Age' field turns yellow or red, it means there hasn't been any new telemetry data for a while - you should probably check on that!

As the flight progresses, and your guesses on burst altitude and descent rate turn into real data, the predicted landing location *will* move around. Your main objective should be to get as close to that predicted landing position as possible, and continue to follow it throughout the flight. With luck, you'll be in place to watch the payload land!

Good Hunting!



