CTG Engage includes a limited set of administrative controls intended for booth staff and system maintainers.

These controls allow routine event operations to be performed without requiring access to the Raspberry Pi desktop or command line.

## Contact Count

The contact count displays the number of contact records currently stored on the appliance.
This can be used during or after an event to confirm that submissions are being recorded.

## Export Contacts

The export control writes stored contact information to a CSV file on an attached USB storage device.
Export contact records before clearing local data or preparing the appliance for another event.

See [[CSV Export]] for the full procedure.

## Clear Contacts

The clear control removes locally stored contact records from the kiosk.

Because this action affects collected visitor data, contact records should normally be exported and verified before they are cleared.

Use this function when:

* An event has concluded
* Contact records have been safely transferred
* The kiosk is being prepared for a different deployment
* Test data needs to be removed

## Reboot

The reboot control safely restarts the ExpoPi appliance.

Use reboot when system-level changes require a restart or when kiosk operation needs to be reset.

Avoid disconnecting power as a substitute for a normal reboot.

## Shutdown

The shutdown control safely powers down the Raspberry Pi operating system.

Always use this control before physically disconnecting power from the ExpoPi whenever practical.

## Normal Operation

Routine booth operation should not require access to Linux, the Raspberry Pi desktop, or a terminal.

That is intentional.

ExpoPi is designed to behave like an appliance rather than a general-purpose computer.