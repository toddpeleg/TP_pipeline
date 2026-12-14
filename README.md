Installation & Documentation found here

https://docs.google.com/document/d/10WqRuIbrM-SlY68Tq0pRLI35-FTzgNZyc_-Meeit5QY/edit?usp=drive_link

v 3.62.1
- updated project xfer to be better at finding textures in the scene for transfer
- updated check scene function to flag for textures that arent sitting in their proper pipeline location (can still publish)
- created new Repath Textures utility to simplify repathing textures to the pipeline location even when textrues are working (but from the wrong directory)

v 3.60.2
- this is a big one
ive completly revamped caching and publishing
- both publish and cache now include a "scene check" which goes thru a checklist of things a scene needs to cache/publish respectively
- added a Shot Tools category for organizing shot specific tools
- Scene caching now shows a list of scene elements you can pick from to cache.. no need to pre select
- Render Layers was redesigned to clear up confusion and make using it more straightforward
- increment menu options were changed to version up and version up with comments
- prolly things ive forgotten i did

v 3.54.5
- fixed the cryptomatte bug - if you hit apply to recreate the render layer .. it will fix it.  new render layer builds wont have the issue

v 3.54.3
- bug fixing things that weren't working as expected (render layers, match light position)

v 3.52.0
- revamped (and fixed) render settings menu.. includes more control now and the ability to save so reapplying doesnt break anything

v 3.51.4
- revamped UI for the asset manager

v 3.50.2
- update to render layers 
merged into a single tool that offers many more option for render layers in addition to the basic ones, with the ability to customize AOVs needed

v 3.48.0
many many juicy updates here
- added custom render layers tool (in the lighting/rendering section)
  the tool is currently setup to build shadow passes and volume passes as needed..
- match light position tool - any new volume or shadow lights created can be matched positionally to any light in the scene for ease
- open / save as updates: filter - now you can filter by tasks in the open/save as menus to help focus on tasks you want to see
- asset manager update: you can now specify in the asset manager how many duplictaes of an asset / cache you want to bring in without having to click the + a bunch of times
 reducing the number will also remove from your scene (once update is clicked)

v 3.42.0
- copy shaders: allows user to copy shaders from a matching asste to another asset (eg.. from shade asset to rig asset)

v 3.41.2
- added right click submenus to open / save as and asset manager to offer access to windows explorer locations as well

v 3.41.0 (new request)
- added a feature in the utlity section, "open in explorer"
offers 3 options
1) opens the project root folder
2) opens the asset or shot root folder of the open scene
3) opens the folder of the current scene

v 3.40.0 (edgar's version)
- added a checkbox to "always prompt for thumbnail" on save
- adjusted export options to include scene name and version automatically 

v 3.39.0
- added support to project xfer for .ass files and associated textures.

v 3.38.0
- cleaned up the ability to add single shot folders to an existing array of shot folders
- added ability to repath multiple references (repath references tab INSIDE relink textures tool)

v 3.36.0
- added persistent menus, if you close the OPEN tool, it reopens with the same setting between asset/shot
- added rename asset/shot tool (under utility) - allows renaming of an asset or shot and all associated files.. references are flagged but still need reconnection if there are any
- fixed a cache issue where new folders created (like asset) werent showing up in the saveas menu without a refresh

v 3.31.5
- updated project xfer to have options for internal sync, outsource and receive
- internal sync: transfering as it was .. all files including work files and options for all dependencies & publishes
- outsource: this is geared towards helpers who are generally working only with publishes and dont need the work files.. also recognizes when bundles were sent previous so bulk files such as textures dont get sent every time.
- receive: this is now its own tool which handles receiving packages as either internal sync or outsource.  If only publishes are received it willautomatically duplicate and create a work file with version to match to keep things organized.  

v 3.29.0
- added save current file to the create asset folder tool - enables user to create folder and save in one step instead of creating folder
  and then going to save as

v 3.28.0 (courtesy Ben Meyer!)
- fixed rig publish to automatically import reference, clean and publish
- allows rigging to occur on referenced models

v 3.27.4
- minor functionality updates to project xfer
- also revamped project xfer UI to feel less cramped

v 3.27.2
- complete revamp of the project xfer tool to make redundant tasks easier

v 3.25.1
- updated "Create Custom Folder" tool to accommodate multi selection in all cases
- added User Pref Xfer which can be used to send user level preferences:
View Settings
Projects Lists
Machine Settings 
- includes ability to send prefs to connected google drive for remote access

v 3.24.1
- introduced a tool to connect to google drive as a drive letter.  Tool lives in TP_pipe>Tp_pipe.
This will not work on school machines..  
Once it is set up, project xfer tool now has a button to sync with google drive so anything selected will save locally and on a specified folder in google drive.

v 3.22.1

open/save as
- added support for subtasks
- added sorting option for subtasks and user in file display

asset manager
- added support for subtasks
- added toggle for listing by task or by name

v 3.20.0
open / save as
- added checkboxes and "hide checked" so user can turn off things that are unnecessary
- drag and drop reorder to assets (not applied to shots.. shots numerical makes sense.. no need to arrange)
- toggle for Task/Name - this changes how the assets are viewed... by task with names below.
or by names with tasks below
- thumbnail is now freeform
- added checkbox and hide checked to file list window
- also allow for viewing non pipelined files (only maya files) in the file view.. with separator for visual ease (this is only for open)

create asset folders
- added task checkboxes to select which tasks you want added upon creation
- included custom option - because why not

create shot folders
- added task checkboxes to select which tasks you want added upon creation
- included custom option - because why not

create tasks
- allows user to create task folders 
- can multiselect in the left window

create workspaces
- allows user to create workspace folders
- can multiselect in the left window
- added a variety of workspaces as options
- houdini and nuke also create default folders 

Load Textures
- one click to make textures visible in gui (useful for animation)

v3.18.1
- fixed broken texture connect tool (and moved to utlity section)
- added relink references if they dont attach due to folder structure name change due to different computers or whatever..
but also added the relinking to happen automatically for references, caches and textures. Button is just for manual use.
- controlled location for exports function to send to task/output/exports (based on open scene)

v 3.17.1
- added playblast function - which is basically mayas playblast function.. but autopupulates the output location to control file structure
- added "browse" function to file>open and file>save as which gives access to the full hard drive for saving and importing outside the pipeline

v 3.15.0
- a re-org of the tools and their groupings in the menu system (to be less confusing)
- all project/file sharing, transferring, syncing has been consolidated into one tool in TP_pipe (Project Xfer)

v 3.14.0 (pi!)
- consolidated everything down to one file - pipeline_menu.py
- added file xfer assist (in the TP_Pipe menu)
  with the UI of asset manager.. this tool allows you to go through all the files on your project and build a list of files to transfer to another machine.  select all files you want and add them to a list.  choose options for including publishes and dependencies..
  then build a folder 
  <project name>/io/file_xfer_assist/<todays date>
  includes a json file.  then run the tool, point to the dated folder (wherever you choose to save it) and click import
