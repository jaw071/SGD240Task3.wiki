Getting back to work for sprint two, I ran into a critical error using SourceTree (see below):
![pushingissue](https://github.com/user-attachments/assets/52fe2312-ca41-4855-ba9b-6b6f9f018dee)

My local and remote branches had somehow become desynced, and I needed to reset the whole system locally and reinstall sourcetree to fix the issue. Part of the issue was also caused by out of date credentials on my local machine, which caused the interfacing software (sourcetree) to fail to connect to my github repository. Eventaully this was fixed, however this took quite a while and limited the remaining work I would aim to get done for Sprint 2. 

I would now be focusing soley on developing the saving system, and leave the loading system for the final assesment later on this semester.

---

I accomplish this goal, I did quite a lot of research over the week through official Unity documentations and unofficial forums:
1. https://discussions.unity.com/t/how-do-i-iterate-over-all-scene-objects-from-an-editor-script/145 
2. https://discussions.unity.com/t/how-do-i-iterate-through-and-identify-all-scene-objects/667
3. https://www.codeease.net/programming/c%23/iterate-through-a-gameobject-in-unity
4. https://docs.unity3d.com/Manual/script-Serialization.html
5. https://unity.com/blog/engine-platform/serialization-in-unity
6. https://docs.huihoo.com/unity/5.5/Documentation/Manual/script-Serialization.html. 

To start with, I knew the most important aspects to save was the gameobject's name, its position, and its rotation. In the code, this is represented as: \
`public string name;`\
`public Vector3 position;`\
`public Quaternion rotation;` \

To actually start saving the objects, the script first creates a list called `SerializableGameObject`, and iterates through all the objects in the scene using the `SerializeGameObject` method. The main function that runs on start calls this function, then converts the list of serializable objects to a JSON format, then writes that data to a file that is accessible right in the same directory as the script. 

There were surprisingly not many issues with the coding process itself, and the time it took to develop this far was slowed significantly only by problems with Unity and the git software I was using to sync my repository to github, my laptop and my pc. 

Continuing from this point into the final development process, The script can definitely be modified to limit the extent to which it saves scene gameobjects. As of now, the scipt is saving the entire Canvas layer, which holds the UI elements that are not part of the "level" per se. I am very happy with the status of the project as of now however, and will be waiting for inclass feedback and instruction to help with more complex development of the eventual user interface I'm hoping to add to control the saving. The loading should also be convenient from this point, as the JSON file seems intuitive to work with and parse. 