IdeaMaker is a list modification program, opened as a secondary window for Ideatron. The window lets you save, load and open lists. All changes are applied immediately after saving to a list.

![image](https://user-images.githubusercontent.com/75689188/233144622-eefc91bb-414f-4dd7-9f0d-f8ff5f69100a.png)
###### The IdeaMaker application window
# The `.idea` file format
These files are saved as plain text and can be opened in the Notepad. They are written like this, for each list:
* Every value separated by `|`
* `@` to separate lists

Example:
```Sandbox|Real-time strategy|First-person shooter|Third person shooter|Simulator|Puzzle game|Action|Action-Adventure|Adventure|Survival|Platformer|Horror|Psychological horror|Sports|Party game|Role-playing game (RPG)|Point and Click@Sandbox|Real-time strategy|First-person shooter|Third person shooter|Simulator|Puzzle game|Action|Action-Adventure|Adventure|Survival|Platformer|Horror|Psychological horror|Sports|Party game|Role-playing game (RPG)|Point and Click|Rage game|Story game|Hard game@Simple/8bit (square wave + sine)|Ambient/Dark ambient|Calm BG|Space-y|Fast-paced|Dynamic-paced@A person|A camera in the skies|An alien|An animal|A robot|A moving piece of geometry (e.g. square)@Open-world|Restricted|Randomized Open-world|Randomized Restricted|```
# How to use IdeaMaker
When opening IdeaMaker, it might not immediately be clear how to use it. It's actually fairly simple.
## Modifying the lists
To edit a list, click `Load`>[list you want to edit]. Then, type whatever you want into the field and click `Add`. This will immediately add the value to the list.
## Saving and loading
To save or load the lists, click `File`>`Save` or `File`>`Load`. This will load/save a file of the `.idea` file format. For more information, see [The `.idea` file format](https://github.com/TPEcool/ideatron/wiki/IdeaMaker#the-idea-file-format).