Getting back to work for sprint two, I ran into a critical error using SourceTree (see below):
![pushingissue](https://github.com/user-attachments/assets/52fe2312-ca41-4855-ba9b-6b6f9f018dee)

My local and remote branches had somehow become desynced, and I needed to reset the whole system locally and reinstall sourcetree to fix the issue. Part of the issue was also caused by out of date credentials on my local machine, which caused the interfacing software (sourcetree) to fail to connect to my github repository. Eventaully this was fixed, however this took quite a while and limited the remaining work I would aim to get done for Sprint 2. 

I would now be focusing soley on developing the saving system, and leave the loading system for the final assesment later on this semester.

---

I accomplish this goal, I did quite a lot of research over the week through official Unity documentations and unofficial forums:
https://discussions.unity.com/t/how-do-i-iterate-over-all-scene-objects-from-an-editor-script/145 
***
 
https://discussions.unity.com/t/how-do-i-iterate-through-and-identify-all-scene-objects/667
https://www.codeease.net/programming/c%23/iterate-through-a-gameobject-in-unity
https://docs.unity3d.com/Manual/script-Serialization.html
https://unity.com/blog/engine-platform/serialization-in-unity
https://docs.huihoo.com/unity/5.5/Documentation/Manual/script-Serialization.html. 

To start with, I knew the most important aspects to save was the gameobject's name, its position, and its rotation. In the code, this is represented as: 
`public string name;`
`public Vector3 position;`
`public Quaternion rotation;`