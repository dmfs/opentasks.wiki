The preferred way to import data from iCalendar files is by using a desktop client or the web front-end of the server (if possible).

Usually you already have the file on your desktop PC and importing them on your mobile device can be a workaround.

Post your experiences of different combinations below.

# With [Radicale](http://radicale.org/documentation/)
1. Do some research, check that this guide is not obsolete and if there are better options. Write them down.
2. Install CalDAV server, [Radicale](http://radicale.org/documentation/) to the server / slave device.
3. Install [required client(s)](http://radicale.org/clients/) to the client / master device.
   * [CalDAV-Sync](https://play.google.com/store/apps/details?id=org.dmfs.caldav.lib)
   * [DAVdroid](https://www.davdroid.com/download/)
4. Do reverse port-forwarding with ADB to get around firewalls and other restrictions for the first try.
   ```sh
   adb reverse tcp:5232 tcp:5232
   ```
5. The steps here onwards assume you chose to install DAVdroid, because it has more modern UI. But you can however choose to follow along anyways. CalDAV is also tested.
6. Continue by opening DAVDroid
7. Add an account by clicking the floating `+`-button.
8. `Login with URL and user name`
   * `Base URL` : `http://localhost:5232`
   * `User name` : anything but empty
   * `Password` : anything but empty
9. `Contact group method` : `Groups are per-contact categories`
10. Now we are talking... literally.
   If you came this far without getting caught to any issues, you have successfully made a connecting with DAVDroid and Radical, Android phone and Linux desktop (assumably).
11. Test the connection by fiddling around with the client app and server's web client `http://localhost:5232`.
12. Continue by creating new collections, calendars or task lists under the account.
13. They should become visible to Radical web client as well as to OpenTasks.
14. Congratulations!
15. Finalizing the setup:

   * Opening the ports
   * Autostart
   * Configuring auto-sync

   ... etc. is heavily dependant on your systems / setups and other factors, so I leave them to you or someone else to write down.


# Using J-Pilot until now

## Palm & J-Pilot on Linux desktop via Kontact -> [ownCloud](http://dmfs.org/wiki/index.php?title=OwnCloud), Android Tasks & [Kontact](http://kontact.org)

### In J-Pilot
1. in _File / Preferences / ToDo_ decide if you want to _Hide Completed ToDos_ to make a smaller file by potentially skipping completed entries upon export.
1. in the **ToDo List**, select _File / Export_ as _iCaldendar_
1. remember where you save the .ics file

### In Kontact
(while I use Kontact, any application that can access the ownCloud data and import iCalendar files should be OK)

<!--
NOTE (Jesse Sivonen, @joas8211)
The following steps seems to be obsolete or incorrect.
I can't find the mentioned import option in Kontact.
The application is seemingly also broken when used with Linux Mint 18.1, Linux 4.5.7 and i3.
-->

1. in the **To-do List** view, select _File / Import / Import Calendar..._
1. select the file you saved in the previous step
1. I strongly suggest you import into a separate Calendar until Android Tasks and CalDAV-Sync are out of beta. The former displays multiple ToDo lists just fine and it's a lot easier if you can delete a whole calendar full of an failed ToDo test without affecting your calendar entries.

### In Android Tasks
import the calendar after your desktop application has finished the import **and synced to the ownCloud backend**. The easiest way to check this of for you to log into your ownCloud web interface and switch to the Tasks app.

## import via Evolution
finding myself unable to multi-select tasks in Kontact (for deletion, but maybe I just operated Kontact wrong), I had a brief try with Evolution. But on import, not all of of my 360ish Tasks seem to have made it in . Plus I found it's offered level of task priorities too short. So I went back to Kontact.

If you bothered to make an import into Evolution and were successful, please update this section.