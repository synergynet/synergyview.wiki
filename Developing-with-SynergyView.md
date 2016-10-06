SynergyView uses Eclipse RCP to build an interface which allows the annotation of videos.  

## Basic Project Setup

Required:
 1. [Eclipse RCP](http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/indigor)
 2. [The target version of eclipse](https://github.com/synergynet/synergyview/releases/download/v2/synergyview_eclipse_rcp_target.zip)

## How to develop SynergyView

Checkout the main SynergyView branch in and in eclipse go to file > import and select General Projects > Existing Projects.  Find where your checked out branch is (it may be in your local git directory) and you can import each of the contained projects this way. (You can import projects from the old or experimental SynergyView branches in the same manner.)

Ensure you have the target version of eclipse unzipped.  In eclipse RCP go to Windows -> Preferences.  Now navigate to Plug-in Development -> Target Platform.  Now select Add then Next with the empty target definition option selected.    Under the locations tab select Add, Directory and then choose the eclipse 3.6.2 folder under the unpacked Target directory.  You should be informed that the target definition has 537 plug-ins available.  Click Finish.  Now ensure that the new target is set as the only selected target definition.  Your workspace is now ready.


## How to run SynergyView from development mode

Open synergyview.product under the synergyview-core project and select to Launch an Eclipse application.

### Javadocs

The Java API for this project can be found [here](http://synergynet.github.io/synergyview/javadoc/).