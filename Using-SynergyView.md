----
## Get SynergyView

You can get a build of SynergyView suited to your system from [the most recent stable release](https://github.com/synergynet/synergyview/releases/tag/v2). 

----
## Before running SynergyView

##### 1. Ensure you have [VLC](http://www.videolan.org/) installed.
(Note: For versions prior to SynergyView 2 you will need [QuickTime](http://www.apple.com/quicktime/download/) installed instead of VLC.)

##### 2. Ensure you have [Java](https://java.com/en/download/) installed.
(Note: If you're using 64-bit VLC please ensure you are using 64-bit Java and the appropriate 64-bit version of eclipse for your OS.) 

----
## Structure

Projects contain
 * Collections
  * The sub-categories within a project (e.g. school, task etc)
  * Each sub-category contains media
 * Imported media
  * All media for analysis
 * Subjects (participants)
  * List these before beginning to transcribe or analyse

----
## Getting Started with SynergyView

 1. Open SynergyView
 2. Create Workspace: 
 3. In Study Workspace directory, select OK or Browse to select where/what to save the workspace as

----
## Create study

 1. In Studies Explorer
 2. Left click > New > Study
 3. Name study 
 
----
## Import media

Either:

 1. Left click on Imported Media > import medial 
 2. Browse to select files
 3. Enter or Select the parent folder (Imported Media in Study)
 4. Select Finish
 
OR

 1. Open finder window
 2. Drag video files from finder window to Imported Media

----
## Create subject/participant ids

Left click subjects > New > subjects > Enter subject name > OK

----
## Create collections

 1. Left click collections > enter Name > enter Details (optional) > Finish
Each collection will appear in the drop down below  “collections”.
 2. Double click on new collection
 3. Left click in Timeline view > Add collection media > Select video(s)
 4. Drag videos to sync	

----
## Create media clips

 1. Left click in timeline > add collection media clip > name > drag/stretch to encompass video clip to transcribe/code
 2. Click Lock button to prevent changes

----
## Create transcript/annotations

 1. Expand media collection
 2. Left click media clip > new> Add new Annotations>  create name (e.g. “transcripts”)   > ok
 3. Expand media clip > double click “transcripts”

----
## Add subjects/participants in annotations

Left click in timeline > Add subject > select subject to add > ok

----
## Play video

 1. ctrl-space to play/pause
 2. ctrl-alt-back arrow to go back 1 frame
 3. ctrl-alt-forward arrow to go forward 1 space
 4. ctrl-alt-2 to move to 2nd subject line etc
(note: sometimes the videos in annotation views won't play at first, you need to move the current position line (often hidden at the start of the clip time-line) slightly, then you can return it to its previous position and play.)

----
## To transcribe

 1. Enter text in “annotation text”
 2. Select subject line
 3. open square bracket [ to start annotations block
 4. close square bracket ] to end annotation block
(note – 1-3 can be done in different orders; annotation blocks can be dragged and size changed directly)

----
## To edit/move/delete annotation blocks

 1. Deselect subject lines
 2. Select annoation block
 3. Left click > edit annotation text > edit text
 4. Left click > delete annotation > ok
 5. Left click > move > select correct subject 

----
## Saving

All things save automatically (there is no undo)

----
## Saving each subject’s annotations

 1. Select subject line > left click > save annotations > browse and name > save.  
 2. To use, left click on subject > Load annotations > browse to find > open

Note: this is not necessary, but useful  when participants are constant across media collections (e.g. teacher across 4 groups)

----
## Saving full transcript for export

In studies explorer: Left click appropriate media collection > 
export > select transcript/annotation to export > next > browse and name > finish
These save as .tsv files, readable by excel, word etc.

----
## Create coding scheme

 1. In studies explorer, select study
 2. In coding explorer > left click > new > project attribute
 3. Name project attribute, include details and change colour. 

Note: Attributes can be hierarchical, to add sub-categories, select parent attribute, left click > project attribute > name etc.  For non-hierarchical coding, create new attributes by de-selecting other attributes and left-clicking in coding explorer. 

----
## Using coding scheme (attributes)

Annotation property view can be opened from the Views menu
 1. Codes (attributes) can be dragged to annotation block
 2. Edit by selecting annotation block (de-select participant line first). Select attribute, use red x to delete

----
## Separate Windows

Sometimes the videos in SynergyView will open in a separate window and may be filtered in an odd way.  If this happens close and re-open SynergyView.

----
## Conversion

If a media file won't play in SynergyView it may not be compatible.  If this is the case you can convert the media to compatible types.

This page has more information on how to do this: [Converting Files For SynergyView](https://github.com/synergynet/synergyview/wiki/Converting-Files-For-SynergyView)

----
## Backing up

Due to a fault with quicktime and the eclipse RCP which SynergyView is built on, a workspace may become impossible to open again when closed.  When this happens the error: "Unable to load Project" appears when SynergyView attempts to open the workspace.  To avoid this regular backups are advised.  There are two methods for backing up:
  * _Copy the entire workspace._  This is the simplest solution but requires a lot of space if the project contains a large amount of media.  
  * _Copy the workspace's .metadata, ProjectDB and .project folders/files._  This is the preferred backup technique and each backup should only be a few MBs in size.  
   * Navigate to your workspace directory before closing SynergyView.
    1. Copy the .metadata folder to your backup location.
    2. Inside each study folder copy the ProjectDB directory and .project files to your backup location.
   * If your project won't open in the future navigate back to the workspace and replace all files and folders with their backed up equivalents where possible.

----
## Recovery

If the "Unable to load Project" error does occur and there are no backups available the following steps may result in a functioning workspace:
  * First create a new workspace.
  * For each project/study under the original workspace:
   1. Create a new study of the same name in the new workspace.
   2. Close SynergyView.
   3. Replace the study's folder in the new workspace with the folder of the corresponding study from the old project.
   4. Reopen SynergyView.
   5. Attempt to drag a media file from the project's Imported Media folder outside SynergyView into the same folder insider SynergyView.  This will give an error but will force the folder inside SynergyView to update and show all the contained media.
  * Ensure you restore each project individually, not all at once.  If a project is corrupt it won't allow you to open SynergyView with it present.  If this occurs you will need to remove the project's folder from the workspace and continue restoring the remaining projects.