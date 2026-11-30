[![GPLv3](https://img.shields.io/badge/Firmware-GPLv3-blue?logo=gnu&style=flat-square)](https://www.gnu.org/licenses/gpl-3.0.html)
[![CC BY-NC-SA 4.0](https://img.shields.io/badge/Hardware-CC_BY--NC--SA_4.0-orange?logo=creativecommons&style=flat-square)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![CC BY-NC-SA 4.0](https://img.shields.io/badge/Enclosure-CC_BY--NC--SA_4.0-orange?logo=creativecommons&style=flat-square)](https://creativecommons.org/licenses/by-nc-sa/4.0/)


:construction: **Under Development**

---

# cloudSmoker2

**cloudSmoker2** is a WiFi temperature monitor for low and slow cooks. It reads a pit probe and up to three meat probes, syncs them onto a cloud dashboard you can open from any browser or phone, and sends push notifications when the pit temperature drifts out of range or a meat cut reaches its target.

<!-- Photo: finished device on the smoker. Replace before release. -->

It's the successor to cloudSmoker1, which I built in 2022 from off-the-shelf modules cobbled together on veroboard. That first version, featured on [Hackaday](https://hackaday.com/2022/08/09/smoking-meat-finds-natural-home-in-the-cloud/), was a practical "hands-on" project to teach me electronics and coding, yet it turned out to be both reliable and useful for years. The revised cloudSmoker2 keeps that spirit but goes further: upgraded components, layout and features, a professional grade printed circuit board, a custom enclosure, and extensive firmware improvements.

## What's different

#### Key changes
* Four temperature probes (pit + 3x meat) with probe insert detection and probe-specific calibration.
* Significantly upgraded electronic components and capability
* External power bank charge monitoring
* Reduced size form-factor with custom PCB and 3D printed case
* Push notifications to your phone to ensure the cook stays on track
* Secure Over the Air firmware updates

#### Detail
There are four temperature probes now, not two. The pit probe is joined by up to three meat probes, where each meat probe has its own done target and its own alert.  All probes feature insert detection. For higher measurement accuracy, an optional  calibration wizard calculates and persistently stores probe-specific calibration factors.

The electronic components have been significantly upgraded in cloudSmoker2, including  a contemporary microcontroller, high quality and efficient power regulation, a higher resolution 16-bit ADC, a modern USB-C connector, ESD protection, and enhanced user interface display and control.  An external antenna significantly improves WiFi reception.

Similar to before, cloudSmoker2 runs from a commercial USB-C power bank, so there's no on-device battery to charge or maintain. However, new to cloudSmoker2, is circuitry to keep a running estimate of the remaining power bank charge and to notify you if power is forecast to run low.

The device form factor has been streamlined, facilitated by surface mount electronics  on a four-layer PCB, designed in KiCad and fabricated and assembled by JLCPCB. The enclosure is 3D printed from a custom FreeCAD model and features a round colour display and a rotary encoder for user controls.  

To ensure the cook stays on track, the system sends push notifications to your phone covering a variety of situations, say if pit temperatures drift or once the meat reaches its target.

Updating firmware to the latest version is easy with cloudSmoker2 giving you the option to pull secure Over the Air (OTA) firmware updates, when available.


## What it doesn't do

It doesn't control the blower and it doesn't run PID. cloudSmoker2 makes it easy to watch a long cook; it doesn't run it. 

The device is designed to be cooker-agnostic, making it a reliable companion for a variety of smokers and BBQ setups.


## Where to start

If you're here to build or use one, go to **Getting Started**. If you want to know why the board, the probes and the enclosure look the way they do, the **Hardware** and **Enclosure** sections explain the design decisions and the trade-offs. 

If you plan to fork the project, read **Forking and Modifying** before you change the signing key or the update address.

## Licences

The firmware is GPLv3. The hardware and enclosure designs are CC BY-NC-SA 4.0.
<br>

<p align="center">
  <img width="700" src="https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Cook%20Images/brisket-with-logo-border.jpg">
  <br>
  <b>V1 cloudSmoker (V2 under development) :warning: replace with updated pic</b>
</p>