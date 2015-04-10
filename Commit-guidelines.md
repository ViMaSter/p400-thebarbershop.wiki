Learning from previous mistakes (_yes, that's self-referencial humor right there..._), a quick summary of hints and tips for easier commit conflict-management.

# Content and ways to commit
More, but smaller commits are to be preferred over one big chunk of changes at all times. Usually, a commit should only change one thing at a time. Doing so, allows for easier delta-debugging and faster packaging.

If the changes are separatable (changed content of the GDD and tweeked a certain mechanic), divide these in as many commits as possible, but as few as necessary.

If more things we're changed, but affect one and the same file (say, changes in a line of code affect multiple mechanics), seperate each changes by adding a new line to the commit. This should be avoided when possible.

# Layout of commit messages
Commit messages should start with either a **+**, **-** or **~** and follow with a **verb** and a small description of the change made.  
>**+ (plus)**:  
 A plus denotes an added component, like a feature or (set of) file(s).  
(Examples: New mesh(es) or texture(s), newly created level(s), new game mode(s).  
>**- (minus or dash)**:  
 A minus or dash denotes a removed component, like a feature or (set of) file(s).  
(Examples: Deleted config file(s), obsolete documentation or (a) no longer needed (set of) file(s).  
>**~ (tilde)**:  
 A tilde denotes changes.  
(Examples: Reworked code or mechanics, new balance of a certain feature, changes to a certain file.)

# Examples

*A new feature has been introduced to the game design document (a Microsoft Word-file), which depends on example sound-files. Both should be added to the version control.*  
**Amount of commmits:** 1  
**Content of commit-message:**  
>\+ Added new mechanic to GDD and placed related example files  

**Reason:** Seperating the GDD and the related example files results in a chicken-and-egg problematic:  
Pushing the GDD first, would result in files, that are referenced in the GDD, but haven't been added yet.  
Only pushing the example files, would result in files, whose description is still left to be commited.

***

*A mesh for the main character is done, and placeholder textures for the floor of Level 2 have been found.  Both should be added to the version control.*  
**Amount of commmits:** 2  
**Content of commit-message:**  
>1. + Added mesh for main character  
2. + Added placeholder textures for floor of Level 2  

**Reason:** Even if both assets might have been created at the same time, a character mesh and floor-texture don't have anything in common. Add the character-mesh and commit the files. Then commit the placeholder textures and commit the files. When you're done working, push both commits 