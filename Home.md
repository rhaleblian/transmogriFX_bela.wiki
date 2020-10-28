## Using TouchOSC as a control surface

Check out the 'osc' branch.

Open `etc/touchosc/transmogriFX.touchosc` in TouchOSC Editor
and send it to TouchOSC running on your device.

Edit `src/osc.cpp` in section labelled 'SITE SPECIFIC CONFIGURATION', matching ports and IP addresses with the running TouchOSC.

When you build and start transmogrifx, faders should move to initial positions. Moving faders will change parameters.