# Release Notes

This page lists the official firmware releases for cloudSmoker2, and notes the status of cloudSmoker1. Each release is published on the [cloudSmoker GitHub releases page](https://github.com/cwgstreet/cloudSmoker/releases). Boards check the stable release for updates, as described on [Updates](Updates).

## cloudSmoker2

### [Version] (first official release)

**Released:** [date]

This is the first official cloudSmoker2 release, so there's no changelog. Later releases will list the changes made since the one before.

Each release has three files: the firmware image, the signed manifest and the signature. Boards that are already running a test build will update through the boot check once this release is published as the stable release. See [Pull-Update Design](Pull-Update-Design) for how the device verifies a release.

## cloudSmoker1 (legacy)

cloudSmoker1 is legacy and is no longer supported. No further firmware, hardware or wiki updates are planned for it.

The last release is [v1.0](https://github.com/cwgstreet/cloudSmoker/releases/tag/v1.0), built for the ESP8266. The cloudSmoker1 design is kept on the `v1-legacy` branch for reference, and the original build documentation is in the legacy section of the wiki. cloudSmoker2 is a separate design on different hardware, so cloudSmoker1 parts and firmware can't be used with it.