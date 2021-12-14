# Each time:

## At Start of Session

* Joel: Open Stable Deployment Timer to Use When Pairing/Mobbing:
  * Pull main (latest stable version) using this gitpod workspace: https://tan-barracuda-x6bvy6pi.ws-us23.gitpod.io/ (Joel's) for a stable mob timer to use when pairing
  * yarn launch
  * Use timer: https://1234-tan-barracuda-x6bvy6pi.ws-us23.gitpod.io/arrested-egg
* Ethan: Prepare Development Gitpod Workspace: 
  * Open Ethan's shared gitpod workspace (https://salmon-heron-pnacfcji.ws-us23.gitpod.io/)

## At End of Session

* Note branch and where we left off at top of To Do

--------------------------------

JOEL: Move below into: https://docs.google.com/document/d/1x7Q7gj5T2reQHIb8eQARVer2ygMMT3j9ifAESlMUuVI/edit (and consolidate)
# To Do:
* Improve how deploy publicly (so can use while coding without stopping timer in the middle while we're working & so can use at other meetups)
  * Quick fix: Create a separate branch in Git and a separate workspace in Gitpod (so can dev on one and run the other) - for example, currently can use: https://1234-tan-barracuda-x6bvy6pi.ws-us23.gitpod.io/arrested-egg 
  * Long term: deploy somewhere
* Move time duration to header
* Remove Overview
* Change Sound toggle to an icon
* Move Notification checkbox to header
* Rename timer.js/html to something like app.js/app.html
* Refactor to make UI code more compact and readable by using components and fewer lines
* Add browser notifications icon to header area to always be visible and able to toggle on/off
* Set volume of sound on Client Settings tab
* Persist client preferences in browser local storage 
* Change timer duration so supports fractions

* Copy goals to main page with option of displaying or hiding - display on the right
  * Provide option for displaying below (don't do it automatically as scrolling would be okay)
* V2: Persist mobsters automatically in cache, provide option to retrieve based on custom route selected for mobtime

* Create vscode plugin
  * Include time not in vscode towards time elapsed
  * Get it to work in gitpod vscode extension

# Off Session Work:
* .gitpod.yml (Ethan)
* Add about and deploy pages in wiki (Ethan)
* Get rid of branches except two working on (Ethan)
* Consolidate https://docs.google.com/document/d/1x7Q7gj5T2reQHIb8eQARVer2ygMMT3j9ifAESlMUuVI/edit (Joel)

# Completed:
* Make the mob tab the main tab
* Default sound button to on
* Remove Overview
* Moved Enable Sound checkbox to header
* Refactor
  * Componentize Sound toggle

# Overview of UI Changes/Notes:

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
