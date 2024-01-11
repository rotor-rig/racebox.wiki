### Steps To Install
The steps to install Racebox are:

* Install Python 3.x (latest version) if it is not already installed
* Download the zip file for the latest Racebox release at https://github.com/rotor-rig/racebox/releases
* Unzip the zip file (**important** - use the `keep folder structure` option) to a folder you choose such as `Documents`
* This creates a new folder called (eg) `racebox-Racebox-230830-01` (you can rename this to `racebox` if you wish)

This new folder should now contain `racebox.py` along with folders such as `lib`, `flags` and `images`\
plus files such as `classes.json` and `README.md`
### Start Racebox
Open a command terminal and navigate to the folder where `racebox.py` is\
Type `python3 racebox.py` in the terminal to start Racebox\
(or possibly `python racebox.py` on Windows)

Depending on your system, you can create a shortcut to the command `python3 racebox.py` so\
the program can be easily started from the desktop or a menu option next time.
### Downloading Python
Python can be installed from [here](https://www.python.org/downloads/windows/) (for Windows).\
On Ubuntu/Debian or other Linux systems it is often already installed.

**Note (Windows):** Python 2.7 may be installed on a Windows system by default. This should be uninstalled - it is an old version, not compatible with Racebox.

**Note (Linux):** On Ubuntu the braille display kernel module prevents serial devices working correctly\
and should be removed. This is caused by a conflict between product ids:

`sudo apt remove brltty`

Once you have Python installed and working, you will probably want to use relays for the sound and lights - the next section of the Wiki covers the extra software you need for this.

### The Configuration File
When you first start Racebox it creates a default configuration file in the Racebox folder (the one `racebox.py` is in). You use this file to fine-tune how Racebox works. It will be called `rbconfig.ini` and the contents will look like this:

`[Signals]`\
`defaulton2off = 0.75`\
`finishon2off = 0.25`\
`defaultsequence = 0`

`[Relays]`\
`serialrelayport = /dev/ttyUSB0`

`[Files]`\
`finshfileusedefaultfolder = True`\
`finishfilefolder = /Documents/`

`[Lights]`\
`defaultsequence = 0`\
`flashonfor = 0.4`\
`flashofffor = 0.4`

In the [Signals] section `defaulton2off` controls the length of the hoot sound. Normally it is 0.75 of a second. The shorter sound for each finishing boat `finishon2off` is set to 0.25 of a second. These are good defaults, but you can change them if you wish. The `defaultsequence` setting controls which sequence is shown by default in the Automated Signals page. Zero means the first sequence (10-5-Go). This is covered in more detail in the Sound Signals documentation.

You will probably need to change settings in the [Relays] section for your USB relay - there is more on this in the USB Relays section of the documentation.

The [Files] section is covered in the documents on Finish Times.

The [Lights] sequence has a `defaultsequence` that works in the same way as [Signals]. The `flashonfor` and `flashofffor` settings let you adjust how the light flashes, but the defaults are usually good for most situations. The number is the time in seconds the light is on or off.
