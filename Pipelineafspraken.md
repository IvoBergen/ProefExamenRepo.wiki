## Project Structur

All assets are in a set structure

* Art
  * Materials
    * Textures
  * Prefabs
  * Shader
  * Animations
  * Model
* UI
* Audio
  * Music
  * SFX
* Scripts
 * Player
 * Systems
 * MovingCube
* Scenes
 * ArtScene
 * DevScene


## Naming Conventions

### General Rules:

* Remove debug logs after testing
* Make comments explain your code
* Make summaries above you classes and own functions 
* Remind your lead-dev when you need a review 

### Variables:

* Use a [Header] to sort your variables 
* Private variables written with ‘_’ before it 
* Don’t use two ‘_’ in your variables
* [Serializefield] private variables without with out first capital letter
* Writing variables with camel Casing, example: “gunAmmo”
* Public variables without ‘_’ 

### Functions:

* Always use Pascal casing
* Give it appropriate titles and functionalities 
* Try to keep public functions to a minimum 
* Avoid using the same name for multiple functions
* Don’t say one thing and do another

### Naming conventions:

* Use && instead of & and || instead of | for comparisons 
* Avoid using single letter names 
* Interfaces start with a capital I 

### Pull requests:

* First pull develop into your branch 
  * If you have merge conflicts always use the stuff from the develop branch
  * If your not sure ask your lead-dev
* Create a pull request and notify your lead-dev of it
* If you get feedback for your code change your code based on your feedback and push it. Then remind your lead-dev for another check 
* After the pull request is merged, delete the branch you worked on




