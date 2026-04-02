# Python Local Library Template
The following is a simple template of a python library that is designed to exist locally on a users device.


 
### Overview
Anyone whoe spends long enough writting code will eventually use modules and libraries.
Ever wondered what it takes to create your own? well its not so difficult once you see how.


### Pre Requisite Knowledge
Before we begin, we need to establish an understanding with some software engineering terminology. This list is short, but you must understand it.
* Module
    * A module is just a code file
    * if a folder has 3 code files in it, one could say the folder has 3 modules.
* Package
    * A package is simply just a folder of modules
* Library
    * For the sake of these instructions, a library is just a bundle of packages.



### The anatomy of a local python library
The way this works, is you have a main folder which resembles the whole library,
Within that main folder, you add your sub folders (these are your packages).
Within each package, you have your modules (these are your files).

So for example, a math function like factorial might be in a operations.py module,
Which is within a MathStuff package, which is within a MyCodeStuff library

Using this example, if you wanted to call this function, you would do the following,
MathStuff.operations.factororial()

Use this visual as a reference,
* MyCodeStuff/                     (root folder)
    * MathStuff/                       (sub folder / package)
        * calculus.py                      (file / module)
        * geometry.py                      (file / module)
    * LogStuff/                        (sub folder / package)
        * errorLogging.py                  (file / module)
        * notificationLogging.py           (file / module)

This sort of structure allows you to make as many different packages as you want that do different things, each of which have as many files as you want that break up the package into modules.pieces


### The toml File
The root folder of the library needs to include a file named pyproject.toml
This file has to be named this Exactly.
This file holds the metadata / configuration options for your library.
You need to configure it properly, if you dont, the library wont work.

There are 3 sections you have to worry about
name = 
dependencies = 
packages = 

* name is the internal name of the library (I would name this to whatever name you decide for the libraries root folder)
* dependencies is an array of strings, where each element is the name of a module your library depends on. Every single module in every single package has to have the names of its imported modules in this array. for example, dependencies = ["numpy", "matplotlib"]
NOTE: IT IS VERY IMPORTANT TO REMEMBER THAT NOT ALL DEPENDED MODULES SHOULD BE ADDED TO THIS ARRAY, IT SHOULD ONLY BE THE ONES THAT ARE EXTERNALY INSTALLED! (numpy counts, time/math do not)
* packages is just an array of strings where each element is the name of your package (the sub folder)

Reference the current state of the toml in the repository for help, it is already setup based on the preconfigured modules.


### Using This Template
This template has 95% of the the code setup.
Here are the abstracted steps,
* Copy the MyLocalLibrary root folder to your device, put it wherever you want.
* add as many sub folders as you need for your packages and fill them with code files to build your package to have as much functionality as you need it to have
* import your modules into `__init__.py` (every single package (sub folder) needs their own version of this file)
* update the toml file
* open a terminal in the root folder, type the following
```bash
pip install -e .
```

Read below for a full tutorial.


## Preparing a new package
* preparing a new package
    * create new sub folder, add code files
    * when done with code, create an `__init__.py` file in the sub folder,
    * do "from . import {module}" inside the __init__.py
    * add a line like this for each module in the package
    * add the name of the new package in the packages array in the toml
    * if any of the modules inside this new package have external dependencies, add them to the array in the toml.

## Adding a module
* adding a module
    * just create a new python file in a package
    * add what you want, then add the modules it imports to the toml (BUT ONLY IF THE MODULE IS EXTERNAL!)

## Initializing the library
* initializing the library
    * once all packages are setup and the toml is filled out properly,
    * open a terminal at the location of the library root folder, type the following,
    ```bash
    pip install -e .
    ```

you are now done.
You should be able to create a new python file anywhere and type,
import {package name}

## Intellisense Code Highlighting
there is a chance that although the code works, the import statement says "could not be resolved". This is a vscode specific thing, follow these steps if you get this issue,

* Intellisense Code Highlighting
    * Ctrl + ,
    * type extra paths
    * find Python Analysis: Extra Paths
    * Click the Add Button,
    * Paste into the box the full absolute path to the library's root folder (the folder with the toml in it)
    * Click Ok
    * (should be fixed)




### additional info
* no need for library name in imports
    * its important to point out that at no point do you have to import the library, you import its modules. (thats atleast how its done here in this template)

* .egg-info
    * if you see this file in your libraries root folder, dont wory, its normal. (its the metastata of the library)

* "Can I keep adding to my library after its setup?"
    * Yes, you can literally just create a new sub folder for a new package, add all your modules, setup the `__init__.py`, update the toml, and your good to start importing the new package. You dont even need to re-run a command.