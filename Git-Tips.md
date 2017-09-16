# Git Tips
This page covers some tips for anyone new to using the GIT tools in visual studio.

## Cheat Sheet

### Staging / Un-staging changes ready for committing
After making changes to code which you now want to commit, in **Team Explorer** go to **Home **> **Changes**.
* To add files to your commit commit, right click the files and select **Stage**. 
* To remove files to your commit commit, right click the files and select **Unstage**. 

### Committing changes locally
Once the correct files are staged, you can commit them locally. In **Team Explorer** go to **Home **> **Changes**, add a commit comment and dont forget to link the comment with the issue using the # notation. For example:
```
Renamed `Entity` directory to `BaseClasses` and changed child file namespaces. #37
```
Then click **Commit Staged** button to commit your changes locally.