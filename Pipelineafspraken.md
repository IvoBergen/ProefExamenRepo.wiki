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
  * other features
* Scenes
  * ArtScene
  * DevScene

***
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

***

## Art Pipeline (Art --> Engine):

* Artists make assets in: Blender
* Export Settings:
  * Scale: 1.0
  * Origin: Center
* Export to `Art/ <the right folder>`
* Animation Controllers are set up by artists 

***

## Texture Pipeline:

* Textures are made with a precreated smart materials
* Artists make textures with: Substance 3D painter
 * Unlit textures
 * Only use base color for the materials
* VFX are done with a shadergraph and VFX Graph

***

## Code Pipeline

### Rules:
* Never commit to main
* Always make pull request to push features to develop
* Always use pull requests
* Always make useful commit descriptions/titels -> (no: "fix" make it "fixed a bug where the player couldn't jump")
* Code Reviews always has to be done by at least 1 group member
* The technical implementations for an Animation Controller is done by developers

### Branching model:
* main → stabiel
* develop → integratie
* feature/ → nieuwe features
* bugfix/* → fixes

### Naming conventions for branches:
* NEVER use captial letters in branch naming
* always write the feature/'the feature your making'
* never use '_' or other symbols except - and /. 
* never use spaces use - instead

### Commit format:
these are all examples of how to make a commit

[Gameplay] Added a stamina system  
[Bug] Fixed not being able to dash  
[Asset] Imported the player model  
[Merge] merged <branch name> into the branch

***

## Feature Pipeline:

### Purpose:
This is used to streamline the process of creating a feature and the rules that apply with it

### Scope:
This feature pipeline applies to all new product features and major functional enhancements. It does not apply to emergency hotfixes, minor bug fixes, or documentation-only changes.

### Roles & Responsibilities:

**Product Owner:**
* Contact with the customer
* Clear line of communications
* Keeps the order in the team
* Prepares the presentations/ documents for the sprint reviews

**Scrum Master:**
* Doing the daily stand up/ stand downs
* Keeps the Click-up updated
* Keeping track of deadlines
* Does the sprint planning

**Lead Artists:**
* Makes the styleguide 
* Checks the assets and textures 
* Checks asset naming conventions
* Does check-ups with other artists

**Lead Developer:**
* Reviews pull requests
* Does check-ups with other developers
* Writes the naming conventions

**Artists:**
* Makes new assets and animations
* Checks-in with lead artist for help
* Checks-in with the scrum master for task requirements

**Developers:**
* Makes new features 
* Checks-in with lead developer for help and task requirements


### Feature Creation:

In the clickup a task will be created including:
* A userstory 
* A Definition of Done
* A Description 
* Dependencies to other tasks
* Priority 
* Story Points

These points are required to be added to the task before development can start

### Feature finishing:

To Finish a feature some requirements have to be met:
* The definition of done is marked off
* There are no dependencies blocking this task
* The feature is tested and no bugs are found
* The pull request is made

***

## Scene Pipeline:

* Leads work on the main level scenes
* Only the designated person will work on baked lighting in the level scenes
* Other team members work in their own scenes

### Scene Naming:
* `Scene-<feature>`
* `Scene-<Name of member>`

for main scenes:
* `Scene-Lvl-01`
* `MainLevelScene`

***

## Build Pipeline:

### Before a build:
* Compile Errors have to be fixed
* No missing assets 

### Version Naming:
* `0.0.1 First beta`
* `0.0.2 Bug Fixed`
* `0.1.0 Build Fixed`

*** 

## Performance Agreements:
TBD

***

## Change Pipelines:
If an assets gets changed:
* Version Number gets increased
* Update the changelog
* Test the new build



