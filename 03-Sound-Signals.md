Racebox connects to USB relays in order to control a hooter system. There is a separate page that goes into the technical detail about the different relays supported.

Automated start sequences are available for `10-5-Go`, `5-4-1-Go` and `3-2-1-Go` start sequences. 

Manual sound signals can also be made at any time and there is a "Manual Signals" page to assist with common situations such as starting infringements, general recalls, shorten course and postponements.

At the finish, pressing the "Finish" button will make a shorter hoot as well as recording the finish time for each boat.

The length of each hoot is controlled by the configuration file `config.ini` which is created automatically in the Racebox folder when the program is started. By default, a normal hoot lasts 0.75 seconds and a finish hoot 0.25 seconds, but this can be altered in the config file. The config section for sound signals looks like this:

[Signals]\
defaulton2off = 0.75\
finishon2off = 0.25\
defaultsequence = 0

The start sequence that is selected by default can be changed. The "defaultsequence = 0" setting means that the first sequence will be selected, which is `10-5-Go`. Setting this to 1 selects `5-4-1-Go` and to 2 selects `3-2-1-Go` by default. Whatever the default setting, the race team can choose another sequence when starting the automated signals.
