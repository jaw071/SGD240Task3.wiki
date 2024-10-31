The final artifact involved the development of the loading script that would handle deserialising the json file created in the first two sprints and loading the gameobjects into the scene. 

I started by created a second scene to test the new script, using the same "autorun on game start" that I used for the saving script. I immedietly ran into problems when the gameobjects would load into the scene, but they would be invisible, as they had no components attached. I had forgotted to save them in the serialization process, so there was no SpriteRenderer or Box Collider 2D component to make them actually function in the scene. Following this, I did more research into how to save and load components from gameobjects into new ones through code alone, and had some success in attaching them. There were also smaller issues along the way like overlapping namespaces which required me to create a new namespace for the GameObjectLoader Script. 

![{E59ECB22-4D26-4858-BECD-EB60188B7F16}](https://github.com/user-attachments/assets/68e98438-24b4-4be9-982a-1fe843f2a6df)

***

At this point, the sole roadblock was the sprite not loading in correctly, and vast amounts of time was dedicated to rewriting the scripts, as well as adding debug console statements to check each step of the saving, loading, and instantiating process (only some of these changes made it into seperate commits, most were merged). 

After a lot of wasted time, I eventually decided to completely scrap the idea of loading each component individaully per object, and just use the pre exisiting prefab objects that already were present in the CorgiEngine unity files. This necessitated a rewrite of both scripts, and I had to do more research into how prefabs could be accessed through Unity's file system. However, this option was vastly superior to the previous, as the sprites loaded correctly.

The GameObjectSerializer script was simplified slightly from this change in direction, and now just had to handle position, rotation, name, and the name of the prefab. 
![{8AAAE604-B4BB-4205-9A39-1EFD6A910797}](https://github.com/user-attachments/assets/0440acc4-e09f-43dc-ac70-5f0638628a94)

***



To keep this project modular in nature, I added in a check to make sure only "platfrom" objects were being saved, which also eliminated all of the extraneous UI elements that were being saved in the previous version of the script. This statement can be expanded in the future to allow more prefabs into the save file, or seperate scripts could be run per "type" of prefab to create seperate save files for whatever purpose.
![{6941B42B-97FD-4539-9862-3E7F4F4677D0}](https://github.com/user-attachments/assets/c45fa65c-2a10-4922-9fbb-393c77b0ad47)


***


To load the prefabs from the file system, I had to create a seperate "Resources" folder that Unity could look inside, which made me have to physically move the prefabs from their original location into an accesssible one. This last step was the most satisfying, as this made everything slot into place and the script to finally work for the first time. 

To make this more functional for review, I deleted redundant test environments that came with CorgiEngine, so the test process now is much easier to understand:
1. Navigate to Assets/CorgiEngine/Minimal
2. Make changes / add platform prefabs in the Minimal Level Saving scene
3. Play the scene > check the file created in Assets
4. Play the Minimal Level Loading scene in the Minimal folder
5. Everything should load in.

Reminder that again, this only works with the Platform prefabs, and will not keep modifications you make to them like changing their size, dimensions. 

References / Research Links:
1. https://dev.to/marufhow/serialization-in-unity-2bmc
2. https://docs.unity3d.com/6000.0/Documentation/Manual/scripting.html
3. https://docs.unity3d.com/6000.0/Documentation/Manual/script-serialization.html
4. https://www.youtube.com/watch?v=N-HJvfVuKRw
