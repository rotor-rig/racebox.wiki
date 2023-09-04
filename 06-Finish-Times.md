### Finishers
To record a boat crossing the finish line, the `Finish` button (top right) makes a short sound signal and adds an empty row to the finish times grid with a finish time. The race team can then add more details after the finish.
### Non-Finishers
To record a boat that does not complete the race successfully you can use the `Non-Finisher` button on the right. This adds a line to the finish times grid that does not have a time or position, but does have a Status column that can be edited to record a reason for not finishing.
### Close Finishes
When a number of boats look like they finish within seconds of each other, you can use the `Approaching Boats` feature at the bottom of the page. This allows you to pre-enter a class and sail number for up to four boats that have not yet finished. When they cross the line, the `Finish` button next to the boat will make the finish sound signal, add the details in a new row on the finish times grid and clear the Approaching Boats details for that box, ready for it to be used again.
### Manually Saving Race Times and Details
When the race is complete, the `Save Finishes` button (bottom right) writes two files, a CSV file (this can be imported into a spreadsheet) and a JSON file. These have the date and time in the filename to help identify them (for example, `finishes-20230831-2116.csv`). The JSON file format will be used for generating results when the Results feature is available. By default, these files are saved in your `Documents` folder, but that can be altered by changing entries under the `Files` heading in `rbconfig.ini` in the Racebox folder:

`[Files]`\
`finshfileusedefaultfolder = True`\
`finishfilefolder = /Documents/`

The `finishfilesusedefaultfolder = True` setting just means that the Racebox program will use your personal set of folders. In Windows that is often `c:\Users\your_user_name` and on Linux is `/home/your_user_name`. if this is set to False, the program will use whatever is set in `finishfilefolder` literally (for example, `c:\tmp\`).
### Auto-Save
Whenever you change something on the Finish Times page, the Racebox program updates a special file called `rbautosave.json` in your home folder (`c:\Users\your_user_name` on Windows or `/home/your_user_name` on Linux). If you close the Racebox program by mistake during a race or your computer stops working, when Racebox starts again any information on the Finish Times page will be restored from this file.
### Reset Finish Box
When the race is over and you have saved the finish times, you can use the `Reset Finish Box` button (bottom right) to clear all details from the Finish Times page ready for the next race.