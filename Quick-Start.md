## Quick Start

This guide assumes CTG Engage has already been installed on a configured ExpoPi appliance.

### Start the System

1. Connect power to the ExpoPi.
2. Allow the Raspberry Pi to boot normally.
3. The configured account logs in automatically.
4. Chromium launches in kiosk mode.
5. CTG Engage opens automatically.

No keyboard or mouse should be required during normal visitor operation.

Visitor Use

Visitors interact with CTG Engage directly through the touchscreen.

The kiosk is designed to function offline for its primary visitor experience. Features that lead to external websites use QR codes so the visitor can continue on their own mobile device.

Contact information entered into the kiosk is stored locally and remains available after the application or appliance is restarted.

### Administrative Access

Administrative controls provide access to functions including:

* View stored contact count
* Export contacts to USB
* Clear stored contacts
* Reboot the appliance
* Shut down the appliance

These controls should be used by booth staff rather than visitors.

### End of Event

Before packing the kiosk:

1. Insert the designated USB storage device.
2. Export contact records to CSV.
3. Verify the export exists on the USB device.
4. Clear kiosk contact data if appropriate for the deployment.
5. Use the built-in Shutdown control.
6. Wait for the Raspberry Pi to shut down before removing power.