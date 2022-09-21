
![RoarEngine](https://user-images.githubusercontent.com/70896924/191485155-a27f0563-9371-42ed-814c-73911809bb2d.PNG)


The image above represent the editor appearance. It is divided in 3 sections: Container, Bank and Configuration

The buttons at the bottom can be used to test the Configurations given to Containers without having to go into play. 

To test the Container with “Play” the Configuration must exist and be present in the Configuration slot of the first section of the window. The Play button spawns a gameobject that will act as an Emitter. It gets deleted automatically when you press stop. If the Play button is used several times the Stop deletes only the last one created, so the remaining game object must be deleted manually.

Fade doesn’t work in editor.