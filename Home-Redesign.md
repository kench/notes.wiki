# Goals

# Cable Organization

* vertical wall racks
* west wall
    * [3U wall-mount rack](https://www.amazon.com/dp/B001YI12A4)
    * [surge protector](https://www.amazon.com/dp/B00077INZU)
    * network switch (?)
    * fiber patch panel (?)
   

## Audio/Video

* Support at least two video outputs
    * HDMI capture card (west wall)
    * Living room 4K television (east wall)
* 4K ready
    * Adding support for 4K should not involve rewiring (modification of living room cable runs)
    * Current HDMI video sources are not 4K - expect that to change over time
* Programmatic control of HDMI switcher
    * Switcher should have RS-232 ports as a minimum.
    * TCP/IP control is a nice to have
    * Alexa support (nice to have)
* Extending the system (number of sources) should not involve extensive rewiring/new cable runs across the living room.
* Support a growing number of HDMI video sources (does not need to be all connected)
    * SNES Classic
    * NES Classic
    * Nintendo Switch
    * Wii U
    * Playstation 4
    * Xbox One
    * PC (west wall)
    * Home entertainment system (east wall)
        * TiVo
        * Steam Link
        * Fire TV
## Power

* Fix wall-wart problem
    * Replace current power strips with [something like this](https://www.amazon.com/Tripp-Lite-Outlet-Cabinet-PS2408/dp/B00005111L/).

## Network

* VoIP <-> POTS network
    * Local 206 area code phone number required for call box
    * Current system: OBi200 using Flowroute
    * Connect POTS devices
        * Panasonic cordless phone system
        * Epson MFP fax machine
        * Future: Amazon Echo Connect landline adapter for Alexa Communications
    
* 10GbE core network
    * Both desktops are connected to a 10Gb core switch.
    * **Proposed new switch:** [EdgeSwitch 16 XG](https://www.ubnt.com/edgemax/edgeswitch-16-xg/)

# Current setup

## Home entertainment system

* Samsung UN55JU6500
* Onkyo TX-NR545
