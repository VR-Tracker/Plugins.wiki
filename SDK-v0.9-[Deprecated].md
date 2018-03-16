# VR Tracker Unity SDK for tag version 1

## 1.Import the plugin asset

You have two choices to get the VR Tracker Plugin, download the files or use the VR Tracker Package.
The VR Tracker folder contains the different sub-folders:
* Plugins, *contains the websocket library*
* Prefabs, *contains some example prefabs*
* Scenes, *you will have the assignment scene that will help you associate the tags to a user*
* Scripts, *contains the different scripts that we provide to handle the communication with our system*
* VRSampleScenes, *contains the environment of the IntroAssignation Scene*
* VRStandardAsset, *contains some standard VR Assets that we use in our assignment scene*

## 2.The IntroAssignation Scene
In the Scenes sub-folder, we have one scene called IntroAssignation.  This contains the tag association routine and is one that needs to be used first before any other scene.
![IntroSceneExample](images/IntroSceneExample.PNG)

As your tracking tags are not assigned only the “*Re-assign my Tags*” option is displayed.  By either using the mouse or if running a VR scene, look, at the “Re-assign my tags” and follow the routine.

## 3. Adding your own scene
On the IntroAssignation Scene, you will find a GameObject called VRTracker, which contains the UNET Network Manager. You will be able to see in the inspector the following information when clicking on it. ([see Unity Tutorial](https://unity3d.com/learn/tutorials/topics/multiplayer-networking/network-manager?playlist=29690))

![SceneAdded](images/SceneAdded.PNG)

After adding you own scene in the Build Settings, add it as the Online Scene in the Network Manager of the VRTracker GameObject, replacing the sample name of “_complete-game” as used in this example.  This will the be the scene that is loaded  after the tag assignment stage has completed.

