

# cloudSmoker2

cloudSmoker2 is a WiFi temperature monitor for low and slow cooks. It reads a pit probe and up to three meat probes, uploads the readings to a ThingSpeak dashboard you can open on any phone or computer, and sends push alerts through ntfy when the pit drifts out of range or a meat probe reaches its target.

This wiki is the detailed documentation for the device. It explains how cloudSmoker2 works and why it's built the way it is, and how to use and build one. The source code, circuit board design and enclosure files are in the [repository](https://github.com/cwgstreet/cloudSmoker), which has its own map of the folders.


<!-- Photo: finished device on the smoker. Replace before release. -->

## Start here

| If you want to | Go to |
|:--- |:--- |
| Use a cloudSmoker2 | [Quick Start](Quick-Start), then [Using cloudSmoker2](Using-cloudSmoker2) |
| Build one, from the board up | [Building a cloudSmoker2](Building-a-cloudSmoker2) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Understand the hardware | [Hardware Overview](Hardware-Overview) |
| Understand the firmware | [Firmware Overview](Firmware-Overview) |
| Change the firmware or publish releases | [Forking and Modifying](Forking-and-Modifying) |
| See what changed in each release | [Release Notes](Release-Notes) |

## How the wiki is organised

The wiki covers two things. The first is the design: the hardware, the board, the enclosure, the firmware and the update system, with the reasons behind each choice and the trade-offs. The second is use: getting started, setting up the device, running a cook, and building a unit yourself.

The sidebar groups the pages by subject. Getting Started and Using cloudSmoker2 cover the device as a user. The Hardware, Board, Enclosure, Firmware and Software sections cover the design. Developers covers forking and licences.

## cloudSmoker1 (legacy)

cloudSmoker1 was the first generation: a two-probe monitor built on an ESP8266 from off-the-shelf modules, on veroboard. It was written up on [Hackaday](https://hackaday.com/2022/08/09/smoking-meat-finds-natural-home-in-the-cloud/) in 2022 and ran reliably for several years.

cloudSmoker1 is legacy and is no longer supported. Its original build documentation is in the legacy section of the sidebar. cloudSmoker2 is a different design on different hardware, so cloudSmoker1 parts and firmware don't work with it.

<p align="center">
  <img width="700" src="https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Cook%20Images/Smoked Brisket and CloudSmoker2 Device.png.jpg">
  <br>
  <b>The original cloudSmoker1 build</b>
</p>

## Licences
[![GPLv3](https://img.shields.io/badge/Firmware-GPLv3-blue?logo=gnu&style=flat-square)](https://www.gnu.org/licenses/gpl-3.0.html)
[![CC BY-NC-SA 4.0](https://img.shields.io/badge/Hardware-CC_BY--NC--SA_4.0-orange?logo=creativecommons&style=flat-square)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![CC BY-NC-SA 4.0](https://img.shields.io/badge/Enclosure-CC_BY--NC--SA_4.0-orange?logo=creativecommons&style=flat-square)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

The firmware is GPLv3. The hardware and enclosure designs are CC BY-NC-SA 4.0. The full details, including third-party credits, are on [Licences and Credits](Licences-and-Credits).


