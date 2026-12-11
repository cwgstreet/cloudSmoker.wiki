# Licences and Credits

cloudSmoker2 is open source hardware and software. Different parts of the project use different licences, so check which applies to the files you're using.

## Licences

| Part | Licence | Covers |
|:--- |:--- |:--- |
| Firmware | [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html) | Source code in `src/`, `lib/` and `include/`. |
| Hardware | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) | KiCad schematic and PCB design, in the `hardware/` folder. |
| Enclosure | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) | 3D models and enclosure files, in the `enclosure/` folder. |
| Documentation | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) | This wiki. |

The GPL requires that any public distribution of the firmware, modified or not, includes its full source under the same licence.

The CC BY-NC-SA licence allows sharing and adaptation for non-commercial purposes, provided you credit the author, share your adaptations under the same licence, and don't sell them.

### Version 1

cloudSmoker1, the original revision, is under the MIT licence. Files from revision 1 on the `main` and `v1-legacy` branches keep that licence. Everything developed for cloudSmoker2 is covered by the licences above.

## Third-party libraries

cloudSmoker2 is built on these libraries, each under its own licence. Their licence notices remain in their source.

| Library | Used for | Licence |
|:--- |:--- |:--- |
| [WiFiManager](https://github.com/tzapu/WiFiManager) | Wi-Fi setup portal | MIT |
| [Bounce2](https://github.com/thomasfredericks/Bounce2) | Button debouncing | MIT |
| [Yet Another Button Library](https://github.com/yergin/YetAnotherButtonLibrary) | Button press types | MIT |
| [ADS1X15](https://github.com/RobTillaart/ADS1X15) | ADS1115 driver | MIT |
| [INA226](https://github.com/RobTillaart/INA226) | INA226 driver | MIT |
| [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) | Display driver | FreeBSD |
| [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) | Bluetooth LE | Apache 2.0 |
| [NewEncoder](https://github.com/gfvalvo/NewEncoder) | Rotary encoder | No licence on the repository. See the note below the table. |

**NewEncoder.** The NewEncoder repository doesn't carry an explicit licence file. The files NewEncoder borrows from the PJRC library carry PJRC's copyright, and that copyright is noted in those files. cloudSmoker2 pins NewEncoder to a fixed commit, and the wrapper code credits the NewEncoder example sketch it was based on.

Some firmware files were built on these libraries. Their attribution appears in the header of each file, and the header keeps the original credits.

## Credits

* **cloudSmoker1** was written up on [Hackaday](https://hackaday.com/2022/08/09/smoking-meat-finds-natural-home-in-the-cloud/) in 2022. That coverage brought the project its first audience.
* **Phil's Lab** is credited for the pi filter approach used on the USB supply.
* **Maverick** makes the ET-732 and ET-733 probes that cloudSmoker2 is designed for. Maverick is a trademark of its owner, and the mention here is to identify compatible probes.
* **The ESP32-C3 platform** is by Espressif Systems, and the firmware is built with the Arduino core for it.
* **ntfy** provides the push notification service.
* **ThingSpeak** is operated by MathWorks and provides the cloud dashboard.

## AI assistance

Parts of the firmware, the hardware documentation and this wiki were written with AI assistance (primarily Claude but also ChatGPT and Gemini), and each was reviewed and edited by the author. Source files say so in their headers. Where the design decisions, the hardware and the testing are the author's, they are credited to the author.

## Trademarks

Product and company names on this site, including Maverick, Espressif, ESP32, KiCad, JLCPCB and Hackaday, belong to their owners. They're used here to identify compatible parts and tools, and not to suggest any endorsement.