# Each time:
## Start
  * Do pull again https://tan-barracuda-x6bvy6pi.ws-us23.gitpod.io/ (Joel's) for a stable mob timer to use when pairing
  * Use timer https://1234-tan-barracuda-x6bvy6pi.ws-us23.gitpod.io/arrested-egg
  * Open Ethan's shared gitpod workspace (for dev)
## End
  * Note branch and where we left off at top of To Do
--------------------------------
# To Do:
* WIP: Add alarm sound icon to header area to always be visible and able to toggle on/off
  * Successfully moved toggle checkbox sound from timer settings tab to the header.
  * Fix what we broke. If we do a compare we will see what we changed.  We created a toggleSound.js.  Previous commit worked.
* Deploy publicly (so can use while coding without stopping timer in the middle while we're working & so can use at other meetups)
  * Quick fix: Create a separate branch in Git and a separate workspace in Gitpod (so can dev on one and run the other) - for example, currently can use: https://1234-tan-barracuda-x6bvy6pi.ws-us23.gitpod.io/arrested-egg 
  * Long term: deploy somewhere
* **(Maybe: Use Nodemon)**
* Rename timer.js/html to something like app.js/app.html
* Refactor to make UI code more compact and readable by using components and fewer lines
* Add browser notifications icon to header area to always be visible and able to toggle on/off
* Set volume of sound on Client Settings tab
* Persist client preferences in browser local storage 
* Move time option to main page
* Copy goals to main page with option of displaying or hiding - display on the right
  * Provide option for displaying below (don't do it automatically as scrolling would be okay)
* V2: Persist mobsters automatically in cache, provide option to retrieve based on custom route selected for mobtime

* Create vscode plugin
  * Include time not in vscode towards time elapsed
  * Get it to work in gitpod vscode extension

Off Session Work:
* .gitpod.yml (Ethan)
* Figure out permissions for workspace
* Add about and deploy pages in wiki (Ethan)
* Clean up this page (Ethan)
* Get rid of branches except two working on (Ethan)

Completed:
* Make the mob tab the main tab
* Default sound button to on
* Remove Overview

Overview of UI Changes/Notes:

Header
* Mute/Unmute
* Notification On/Off
* Set the duration

Goals
* Existing (no changes)

Roles
* Similar to Goals tab (commas for adding multiple roles)
* Clarify what order does

Mob 
* Add Goals

Improve where the controls are (not to the right, for example Edit)

Other consolidation, names of tabs
