# GitFlow

Deze pagina gaat over de gitflow.

## Naming Coventions

Branch naming is dependant on the type of branch:

```
feature/the-feature-name
bug/the-bug-your-fixing
documentation/what-your-implementing
```

* Use the name of your feature for branch naming, written in lowercase letters with dashes (-). For example: new-feature.
* Use only letters (a–z, A–Z), numbers (0–9), and dashes (-). Avoid using spaces, underscores (_), or non-alphabetical characters.
* Do not use two dashes in a row in your branch name. For example: do not do huis--nieuw; instead use huis-nieuw.
* Do not end your branch name with a dash. Example: do not use huis-nieuw-; instead use huis-nieuw.
* Be clear in your naming based on what you are making or doing. For example, if you are working on an inventory system, name your branch inventory-system. If you are adding trees as an artist, you could name it tree-implementation.
* When creating commits and/or pull requests, be clear in your naming and add a description explaining what you added or created.

***

## Branch Usecase

* We use branches to seperate different features or art implementation, for every different feature we make a new branch.
* They get remerged into develop whenever the feature is finished and tested
* Branches get remerged into develop through a pull request

***

## Conflicts

If you have any conflicts in your branch while mergen to develop, you always use the file thats based on the develop branch except if you have explicit permission from your lead-developer

***

## Final Version

The final version of the game will be pushed from the develop branch into the main branch with a release push

***

## Pull Requests

* When your done with your feature, documentation, art implementation, etc. You will make a pull request and the lead-dev or lead-artist to check the pull request
* when changes are requested the person who made the pull requested will fix those changes and this will repeat until the lead approves the pull request
* It will be merged into the develop branch and the branch that got merged will be deleted

***

## Documentation Files

Specific files like gif, screenshots. Will be placed outside the main game folder but still inside the git structure so they can be used in the ReadME.

***

## Excepted Files from the git
 
* default-2020.dwlt
* EditorUserSettings.asset

***

## Large Files

* We use github LFS






