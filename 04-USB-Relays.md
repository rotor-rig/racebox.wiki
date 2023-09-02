To control hooters and make sound signals, Racebox works with USB relays, which are simply switches to turn an electric circuit on and off.

To install support for a relay it is important to identify what type it is.
### HID Relays
HID relays do not appear to work reliably with Python on Windows, so at this point they are not supported by Racebox. It may be possible to get the software module to work, but it is not straightforward. Therefore the instructions here relate to Linux systems only.

Racebox supports one commonly found HID relay with a vendor ID (VID) of 16c0 and product ID (PID) of 05df. These sometimes have www.dcttech.com written on the relay.

On Ubuntu and Debian systems, install **usbrelay** like this:

`sudo apt install usbrelay`

Installing usbrelay adds required HID libraries and solves some permissions issues on Linux platforms. Typing usbrelay in a terminal session should list your relay if it is plugged in. You can then check the details and check it is supported by Racebox.

To install the Python HID support, in a terminal type:

`pip install hid`

As only one HID relay is supported, this should now work by default if you plug it in and start Racebox.
