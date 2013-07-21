The preferred way to import data from iCalendar files is by using a desktop client or the web front-end of the server (if possible).

Usually you already have the file on your desktop PC and importing them on your mobile device can be a workaround.

Post your experiences of different combinations below.


## Palm & J-Pilot on Linux desktop -> [ownCloud](http://dmfs.org/wiki/index.php?title=OwnCloud), Android Tasks & [Kontact](http://kontact.org)

###In J-Pilot
1. in _File / Preferences / ToDo_ decide if you want to _Hide Completed ToDos_ to make a smaller file by potentially skipping completed entries upon export.
1. in the **ToDo List**, select _File / Export_ as _iCaldendar_ file
1. remember where you save the .ics file

###In Kontact
(while I use Kontact, any application that can access the ownCloud data and import iCalendar files should be OK)

1. in the **To-do List** view, select _File / Import / Import Calendar..._
1. select the file you saved in the previous step
1. I strongly suggest you import into a separate Calendar until Android Tasks and CalDAV-Sync are out of beta. The former displays multiple ToDo lists just fine and it's a lot easier if you can delete a whole calendar full of an failed ToDo test without affecting your calendar entries.

###In Android Tasks
import the calendar after your desktop application has finished the import **and synced to the ownCloud backend** (the easiest way to check this of for you to log into your ownCloud web interface and switch to the Tasks app.