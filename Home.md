# cloudSmoker2 BBQ Temperature Monitor - Version 2

[![GPLv3](https://img.shields.io/badge/Firmware-GPLv3-blue?logo=gnu&style=flat-square)](https://www.gnu.org/licenses/gpl-3.0.html)
[![CC BY-NC-SA 4.0](https://img.shields.io/badge/Hardware-CC_BY--NC--SA_4.0-orange?logo=creativecommons&style=flat-square)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![CC BY-NC-SA 4.0](https://img.shields.io/badge/Enclosure-CC_BY--NC--SA_4.0-orange?logo=creativecommons&style=flat-square)](https://creativecommons.org/licenses/by-nc-sa/4.0/)


# :construction: **Under Development**

---


# Project Summary

The **cloudSmoker** is a WiFi-enabled barbeque temperature monitor designed to take the guesswork out of low-and-slow cooks. 

Building on the reliable foundation of the original cloudSmoker1 2022 release, Version 2 modernises the platform with a focus on precision, expanded capabilities, and a more comprehensive hardware design.

### What’s New in cloudSmoker2
*   **Expanded Monitoring:** Now supports up to four temperature probes for lager cooks.
*   **Enhanced Precision:** Improved measurement accuracy and response via higher-resolution ADC, optimised bias resistor selection plus improved filtering and ADC management.
*   **Modern Hardware:** Upgraded to a contemporary microcontroller, a refreshed display, and a custom 3D-printed enclosure.
*   **Professional Build:** Transitioning to a custom-manufactured PCB using contemporary SMD (Surface Mount) components for increased reliability and a more compact footprint.
*   **Refined Software:** Features seamless OTA (Over-The-Air) firmware updates, streamlined configuration menus, and robust exception monitoring.

### How it Works
The device tracks critical data points, such as pit and internal meat temperatures, and syncs them to an IoT dashboard. This allows for remote monitoring of real-time graphs and gauges from any browser or smartphone. 

To ensure the cook stays on track, the system sends push notifications if temperatures drift or once the meat reaches its target. The project is designed to be cooker-agnostic, making it a reliable companion for a variety of smokers and BBQ setups.

Note:  cloudSmoker deliberately does not manage blower control or implement PID functionality.
<br>

<p align="center">
  <img width="700" src="https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Cook%20Images/brisket-with-logo-border.jpg">
  <br>
  <b>V1 cloudSmoker (V2 under development)</b>
</p>