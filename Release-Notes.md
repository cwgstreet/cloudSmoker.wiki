# Release Notes

This page lists the official firmware releases for cloudSmoker2. Each release is published on the [cloudSmoker GitHub releases page](https://github.com/cwgstreet/cloudSmoker/releases). Boards check the stable release for updates, as described on [Updates](Updates).

## cloudSmoker2

### 1.2 (version 102): first official release

**Released:** 12 December 2026

This is the first official cloudSmoker2 release, so there's no changelog. Later releases will list the changes made since the one before.

The release has three files:

| File | Size | Purpose |
|:--- |:--- |:--- |
| `firmware.bin` | 1415184 bytes | The firmware image. |
| `manifest.txt` | 326 bytes | The signed description of the image: version, size, hash and download address. |
| `manifest.sig` | 72 bytes | The signature the device checks against the project's public key. |

The image SHA-256 is `eab4a8ac458f35a92bf4060095bcb501b9fab2d040fe6936c985a6b4ab4e41bd`.

The release is on the [cloudSmoker2-1.2 tag](https://github.com/cwgstreet/cloudSmoker/releases/tag/cloudSmoker2-1.2). Boards read the stable release, [cloudSmoker2-stable](https://github.com/cwgstreet/cloudSmoker/releases/tag/cloudSmoker2-stable), which holds the same manifest and signature. A board that boots online with no cook stored installs this release. See [Pull-Update Design](Pull-Update-Design) for how the device verifies it.

Boards built before this release, and running version 1.1, update to 1.2 at their next start-up. Boards built from this release report `firmware 1.2


## cloudSmoker1 (legacy)

cloudSmoker1 is legacy and is no longer supported. No further firmware, hardware or wiki updates are planned for it.

The last release is [v1.0](https://github.com/cwgstreet/cloudSmoker/releases/tag/v1.0), built for the ESP8266. The cloudSmoker1 design is kept on the `v1-legacy` branch for reference, and the original build documentation is in the legacy section of the wiki. cloudSmoker2 is a separate design on different hardware, so cloudSmoker1 parts and firmware can't be used with it.