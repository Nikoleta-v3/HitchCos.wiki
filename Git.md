### Setting up git

Initially we need to set up git. 

git keeps track of the entire history of a project. This does not only mean keeping track of what was done but also who did it. So we start by telling git who we are by running the following two commands:

```shell
$ git config --global user.name "Your Name"
$ git config --global user.email "Your Email"
```

**Note** this is not data that is being collected by any cloud service or similar. It just stays with your project.

**Windows**
Note that all these commands work on the anaconda prompt but if you want to use tab completion you can use the git bash command line specifically for git.


Moreover, we are going to set [Nano](https://www.nano-editor.org) as the default editor for git. For unix you can use the following command:

```shell
$ git config --global core.editor "nano"
```

We are going to use Nano later in order to write a commit message.

### Initialising a git repository

In order to demonstrate how version control with git works we are going to use the `euroscipy2024` folder we created before.

We need tell git to start keeping an eye on this repository (folder/project). While in the `euroscipy2024` directory type:

```shell
$ git init
```

You should then see a message saying that you have successfully initialized a git repository.

### Staging and committing changes

To see the status of the repository we just initialized type:
 
```shell
$ git status
```

There are various pieces of useful information here, first of all that `README.md` is currently not a tracked file.

We are now going to track the file:

```shell
$ git README.md
```

Run `git status again`. We see that `README.md` file is now ready to be "committed".

```shell
$ git commit
```

When doing this, a text editor should open up prompting you to write what is called a commit message. In our case the text editor that opens is Nano. 

For the purposes of using git Nano is more than a sufficient editor, all you need to know how to do is:

```
- Write in Nano: just type;
- Save in Nano: Ctrl + O;
- Quit Nano: Ctrl + X.
```


Type the following as the first commit message:

```shell
Add README file

An empty README file. 
```

save and exit.

git should confirm that you have successfully made your first commit.

**Note** A commit message is made up of 2 main components:

```shell
<Title of the commit>

<Description of what was done>
```

- The title should be a description in the form of "if this commit is applied `<title of the commit>` will happen". The convention is for this to be rather short and to the point.
- The description can be as long as needed and should be a helpful explanation of what is happening.

A commit is a snapshot that git makes of your project, you should use this at meaningful steps of the progress of a project.

### Ignoring files

There is still a file in the repository that is currently not being tracked. This is `src/README.md`. 

We do not want to keep tract of that files as it not related to our project.

To tell git to ignore these files we will add them to a blank file entitled `.gitignore`.

Open your editor and open a new file (`File > New file`) and type:

```shell
src/README.md
```

Save that file as `.gitignore` and then run:

```shell
$ git status 
```

We see now that `git` is ignoring the file but is aware of the `.gitignore` file.

### Tracking changes to files

Let's assume that we want to add some information to our `README` file.


1. Save your file and confirm that git detects the change in one file.

```shell
$ git status
```

Our file is now in the modified state, as `git status` tells us.  

To see what has been modified you need to type:

```shell
$ git diff README.md
```
and press `q` to exit.

To "stage" the file for a commit we use `git add` again:

```shell
$ git add README.md
```

Now let us commit:

```shell
$ git commit
```

With the following commit message:

```
Change add two numbers function to add two even numbers
```

Finally, we can check the status: 
```shell
$ git status
```
to confirm that everything has been done correctly.    

### Exploring history

`git` allows us to visualize the history of a project and even to change it. To view the history of a repository type:

```shell
$ git log
```

This displays the full log of the project.


We see that there are 3 commits there, each with a seemingly random set of numbers and characters. This set of characters is called a "hash".

The first commit with title `adds addition script` has hash: aab73629642568b9be5ca5faa5e091ea9a629d67.

**Note** that on your machines this hash will be different, in fact every hash is mathematically guaranteed to be unique, thus it is uniquely assigned to the changes made.

Hashes can be very useful, e.g. to re-create an earlier state of the project.

### Creating branches

Branches allow us to work on different versions of the same file in parallel, which is very important when developing software, but also when we do research.

When typing `git status` we have seen that one piece of information regularly given was:

```shell
On branch master
```

This is telling us which branch of "history" we are currently on. We can view all branches with the command:

```shell
$ git branch
```

This shows:

```
* master
```

So currently there is only one branch called master.


###  Merging locally
The `git merge` command integrates changes from a branch into the currently checked out branch. Before merging, make sure to have checked out 
the target branch. In our example we merge changes from the "implement-add-odd-numbers" branch into the "master" branch.

Before merging, always make sure you are on the *target* branch:

```shell
$ git checkout master

Switched to branch 'master'
```

Now use the `git merge` command to bring in the changes from the "implement-add-odd-numbers" branch.
It is good practice to always append the `--no-ff` flag to `git merge` to create a dedicated merge commit. In this way one can later identify changes in the code that are a result from a merge.

```shell
$ git merge implement-add-odd-numbers --no-ff 
```

In your editor, the commit message will already be present, you can leave it as is or add more detailed information. Save and close the editor.

## Exercise:
1. Confirm that the changes from the branch `implement-add-odd-numbers` are properly merged into the master branch.

## Solutions:
1.
```
$ git log
```

Pro tip: To visualize the tree structure of branches and commits, use the following `git log` command:

```shell
$ git log --pretty=oneline --graph --abbrev-commit

*   c1ba40d (HEAD -> master) Merge branch 'implement-add-odd-numbers'
|\  
| * fadd60e (implement-add-odd-numbers) implement function for adding odd numbers
|/  
* d80f1c9 change add two numbers function to add two even numbers
* 3fca9d1 Add .gitignore
* 8487ec4 Add addition script
```

