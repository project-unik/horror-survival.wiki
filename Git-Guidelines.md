### Requirements

- [Git LFS](https://git-lfs.github.com/)

### Clone the Repository

1. If you haven't already, [generate an SSH key](https://help.github.com/articles/generating-ssh-keys/)
2. `git clone git@github.com:project-unik/horror-survival.git`

### Handling the map and new blueprints
Do not work directly on the main map. Instead create a copy of the map you are currently working on in the '/Content/testing/'-folder. Create and test your blueprints in this copied map. After you have finished implementing your work, you should first pull all new data from the remote server, then place your new blueprints in the main map and push your changes immediately to the remove server in order to avoid conflicts.

### Assets

We use Git LFS to store all asset files in order to reduce repository size.
The suffixes of files treated by LFS can be found in `.gitattributes`. __Do
not commit assets not handled by LFS__. If you create an asset with a suffix
not listed in `.gitattributes`, add it!