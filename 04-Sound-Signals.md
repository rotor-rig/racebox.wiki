Racebox connects to USB relays in order to control a hooter system. There is a separate page that goes into the technical detail about the different relays supported.

Automated start sequences are available for `10-5-Go`, `5-4-1-Go` and `3-2-1-Go` start sequences. 

Manual sound signals can also be made at any time and there is a "Manual Signals" page to assist with common situations such as starting infringements, general recalls, shorten course and postponements.

At the finish, pressing the "Finish" button will make a shorter hoot as well as recording the finish time for each boat.

The length of each hoot is controlled by the configuration file `config.ini` which is created automatically in the Racebox folder when the program is started. By default, a normal hoot lasts 0.75 seconds and a finish hoot 0.25 seconds, but this can be altered in the config file. The config section for sound signals looks like this:

`[Signals]`\
`defaulton2off = 0.75`\
`finishon2off = 0.25`\
`defaultsequence = 0`

The start sequence that is selected by default can be changed. The "defaultsequence = 0" setting means that the first sequence will be selected, which is `10-5-Go`. Setting this to 1 selects `5-4-1-Go` and to 2 selects `3-2-1-Go` by default. Whatever the default setting, the race team can choose another sequence when starting the automated signals.
### Auto Signals
To set up a start, select the Auto Signals tab in Racebox. This is a simple interface, so you only need to set the time of the first start, the number of starts, and the start sequence you want to use.

To begin the start sequence press the `Start Countdown` button. If any of the signals are in the past, Race box will ignore them. So it is possible to stop and restart a start sequence in the middle of a countdown if this is necessary.

The next start time and time to the start and shown in the coloured boxes to make them easy to see. If anyone is over the line at the start you can use the `Hoot` button at the bottom left to signal this. If you need to add a start to the sequence due to a General Recall the `Add Start` button does this for you. Otherwise you can choose to stop the countdown and set up a new sequence.
### Manual Signals
This page has useful guidance on flags and special situations in which extra sound signals might be used. The buttons on this page can be used to make multiple sound signals with an even gap between them. Of course, the `Hoot` button at the bottom left can also be used.