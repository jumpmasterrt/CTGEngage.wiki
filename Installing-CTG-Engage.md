## Overview

CTG Engage is intended to run as a dedicated kiosk application, with ExpoPi serving as the reference Raspberry Pi appliance.

A complete installation consists of two major components:

1. The underlying Raspberry Pi kiosk environment.
2. The CTG Engage application and configuration.

The official release package should be used for deployments rather than an active development checkout.

### Before Installing

You will need:

* A compatible Raspberry Pi
* Touchscreen display
* Raspberry Pi OS environment configured for ExpoPi
* USB or system storage for the installation
* The current CTG Engage release package
* The published checksum for that release
* A dedicated non-administrator user account authorized to run Engage (for example, ctg@expopi, rather than an administrative account). 

### Verify the Release

Before installation, verify the downloaded release archive against the checksum published with the GitHub release.
This confirms that the package was downloaded correctly and has not been altered.

### Install the Application

Extract the CTG Engage release into the location used by the ExpoPi kiosk environment.
The deployment must preserve the application’s directory structure, configuration, media, and supporting files.
The kiosk launcher should then be configured to open the installed CTG Engage application automatically when the authorized desktop session starts.

### Required ExpoPi Configuration

For the V1 reference appliance, the operating environment must provide:

* Automatic login of Engage Authorized account
* Automatic Chromium startup
* Chromium kiosk mode
* Touchscreen input
* Chromium on-screen keyboard extension
* Local persistent storage
* USB storage access
* Permission to execute controlled reboot and shutdown functions

### First Boot Verification

After installation, restart the appliance and verify:

1. The system boots without requiring user input.
2. Engage authorized user account logs in automatically.
3. Chromium starts automatically.
4. CTG Engage opens in true kiosk mode.
5. Touch input works.
6. The on-screen keyboard appears when required.
7. Contact information can be entered and persists.
8. Contact records can be exported to USB.
9. Contact count and clear functions work.
10. QR codes display correctly.
11. Reboot and shutdown controls function.

A deployment should not be considered complete until this acceptance check passes.