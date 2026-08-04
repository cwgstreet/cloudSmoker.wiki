# Power Regulation

## 5V Rail

The 5V rail is directly provided by a commercial 5V Power Bank through the USB-C connection, presumably as lower lithium battery voltage is regulated through boost switching power regulation circuitry.  

### Pi Filter
Based upon a _Phil's Lab_ circuit design video, I decided to include a [Pi Filter](https://emobility.academy/term/what-is-a-pi-filter/j footprint immediately following ESD protection / TVS diode on the USB-C input. 

A Pi Filter circuit is a simple filter to reduce ripple and high frequency noise to provide stable voltage to sensitive downstream electronic components.  

By placeholder footprint, I put in a compact three-component placeholder design for future upgrades to input power filtering if I later discover that I have a power quality issue. 

## 3V3 Rail