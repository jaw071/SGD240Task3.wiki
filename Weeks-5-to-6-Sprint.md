Link to the Trello board documenting progress here: https://trello.com/b/NEVWPhdl/sgd240leveleditorprogress

Downloading and installing the Corgi Engine to my unity project was a difficult task, and I ran into lots of problems trying to get it to work. I had to first install the correct version of Unity (2022.3.44f1) and keep it consistent across my pc and laptop with the same Visual Studio code extensions to work with Unity C# code. There were two different corruptions during the installation that forced me to restart, which I eventually fixed by fully uninstalling Unity and rebooting my pc.

To sync across from my pc to my laptop, and to keep track of progress, I created this repository with a unity .gitignore to handle the project files. The initial repository worked fine with the blank unity project, but as soon as I imported Corgi Engine, Source Tree kept crashing trying to load all the changes. I couldn't find any relevant gitignore files for Corgi Engine to fix this issue, but trying to commit and push the changes on my more powerful pc at home made it work. This one commit changed 8700 files and created 4,500,000 additions, which definitely explains why Source Tree was crashing on my weaker computer. Thankfully, both computers should be able to handle any subsequent changes, as any future commits will only be modifying what is already there.

To be able to work with Corgi Engine to develop my save and loading system I had to get familiar with what it could do, so I played through all the demo levels and the explainer levels that showcase all the features. I also had a quick glance through of the documentation to see if I could find anything relevant; there seems to be a [built in save and load class](https://corgi-engine-docs.moremountains.com/save-and-load.html) for specific objects that I may be able to adapt into iteratively saving a whole level into a file - more experimentation is needed however. 

There is also a barebones "minimal" level that only has the bare minimum for the engine to function correctly, that will likely serve as the basis for my test environment for my system.

There was a serious fault with my GPU drivers on my main work pc, which completely messed with my schedule and work. Using an up to date AMD driver caused my computer to constantly crash, and I was unable to fix it for the entire second haf of the week. Following what I saw online was no help, and I eventaully had to reset my entire computer to install my drivers back up from scratch. 

TODO
- try out iteratively saving objects to an array and then a file

Next sprint will be focused on implementing the saving and loading a file into a scene. Hopefully my computer is more stable for this sprint.