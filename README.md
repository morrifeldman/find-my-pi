# Find my Pi

A page for a phone's home screen that opens a Raspberry Pi connected to the
phone's hotspot. The hotspot changes its address range, but gives the Pi the
same last number each time. The page reads the phone's own addresses through
WebRTC, puts the Pi's last number on them, and opens the one that answers.

Browsers show a page those addresses only if it may use the microphone.
Nothing is recorded or sent anywhere.
