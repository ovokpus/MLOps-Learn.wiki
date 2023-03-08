Git is a version control system for managing and tracking changes in code. In previous labs, you learned how to use commits, branches, and other tools to manage workflows. Developers also use other tools in Git and some are more commonly used and apply to a wider range of scenarios than others.

In this lab, you'll work on a subjective list of the top 10 Git commands. These commands will cover a wide range of use cases and with them, you'll be equipped to efficiently manage workflows like an expert. To give you the most benefit, this lab won't cover some of the most basic or common commands, such as clone, push, pull and merge. While those are certainly among the most used and useful commands, they're common enough you probably won't have any issues remembering them. 

Clone the Repository:

```bash
git clone https://github.com/cloudacademy/example-git-repo.git
cd example-git-repo

# Confirm that your codebase currently has no modified files:

git status

# Make a change to one of your tracked files:
echo "new line" >> index.html
git status

# Now, stash those changes:

echo "new line" >> index.html
git status
```


This output confirms that your changes are stashed. A git status command will show that there are currently no modified files:
![image](https://user-images.githubusercontent.com/64817005/223596480-dd973cc2-fa3b-42a3-b481-8c07d1b10441.png)

Similarly, the git stash list command will show any stashed changes:

![image](https://user-images.githubusercontent.com/64817005/223596553-1ee35b34-dbb4-4b12-ba7c-e4464cac19f6.png)

Restore your stashed changes:
```bash
git stash pop
```
![image](https://user-images.githubusercontent.com/64817005/223596610-032287b7-5fe5-4997-b7d3-8180e11604e0.png)


As you can see, your index.html file has been restored to its modified state. Among other reasons, stash and pop are useful tools if you want the ability to make sweeping changes to a codebase while preserving the state of some of your changes.

Next, you'll work with git blame. Try the git blame command for the README.MD file:

```bash
git blame README.MD
```

The output from a git blame command will show each line of a file as a row. From left to right, each row will include:

A commit ID
The name of the committer
The timestamp of the change made
The content of the line
Developers use this command, among other reasons, if they need to know who made a certain change or how long ago the change was made.
















