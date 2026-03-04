# Code conventions

This page is going to talk about code conventions for our project

## General rules

* Always remove your `Debug.Log` after testing
* Make Summaries above your class and self made functions to explain your code
* Remind your lead-dev when you need a review
* Don't say one thing and do another

## Variables

* Use a Header to sort your variables
```
[Header("Refrences")] //example
```

* private variables are always with '_' before it
```
private GameObject _block; //correct way

private GameObject block; //wrong way
```

* Don't use two '_' in your variables 
```
private GameObject _blockRotating; //correct way

private GameObject _block_Rotating; //wrong way
```

* Serializefield private variables without first capital letter
```
[Serializefield] private GameObject _block; //correct way

[Serializefield] private GameObject _Block; //wrong way
```

* Write variables with camel Casing

```
[Serializefield] private GameObject _blockRotating; //correct way

[Serializefield] private GameObject _BlockRotating; //wrong way

[Serializefield] private GameObject _Blockrotating; //wrong way
```

* Public variables without an '_'
```
public GameObject blockRotating; //correct way

public GameObject _blockRotating; //wrong way
```

* make Actions with an 'on' before it 
```
public static event Action onButtonPressed; //correct way

public static event Action ButtonPress; //wrong way
```

## Functions

* Always use Pascal casing
```
private void BurnHouse() //correct way

private void burnHouse() //wrong way
```

* Give it appropriate titles and functionalities
* Try to keep public functions to a minimum
* Avoid using the same name for multiple functions

## Naming Conventions

* Use && instead of & and || instead of | for comparisons
```
if(variable a && variable b == true) // correct way

if(variable a & variable b == true) // wrong way

if(variable a || variable b == true) // correct way

if(variable a | variable b == true) // wrong way
```

* Avoid using sing letter names/variables
```
private GameObject _block; //correct way

private GameObject _b; //wrong way
```

* Interfaces start with a capital I
```
public Interface _Interface; //correct way

public Interface _interface; //wrong way
```

## Pull requests

1. First pull develop in your branch
  * If you have merge conflicts always use the stuff from the develop branch
    * There are exceptions to this rule
    * If your not sure ask your lead-dev
2. Create a pull request and notify your lead-dev of it
3. If you get feedback for your code: change your code based on your feedback and push it. THen remind your lead-dev for another check
4. After the pull request is merged, delete the branch you worked on