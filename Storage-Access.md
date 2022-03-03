This engine asks for storage access for the following stuff:
---
* Reading files (.txt .ogg)
* Modifying the storage (creating files and folders)
---
However this is partial support and not always it's going to work (I guess)
More support (songs, charts, images, etc) is going to arrive soon once I find a good Psych Version to be based off (0.3.3 worked fine but I had a couple of problems) so enough talking and let's get with the folder tree or something.
# File structure
(internal storage aka /mnt/sdcard/)
1. sancoengine_files (parent folder)
2. data (folder)
- 2.1 freeplaySongList.txt
- 2.2 freeplayColors.txt
- 2.3 customsongs.txt - Works the same as freeplay song list but it's used for the external music state
3. hitsounds (folder)
- 3.1 hitsoundsList.txt - Not created, you have to manually make it and add the hit sound name that you want to add
- 3.2 <yourhitsound>.ogg - Has to be an .ogg file or else it won't work lol
4. scripts (folder, doesn't have any support)
5. songs (has partial support, only used for the external music state, state isn't available in 0.1)
6. readme.txt - made for info and shit 