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

There are still two files in the repository that are currently not being tracted. These are `if-statements.py` and `while-loops.py`. 

We do not want to keep tract of those files as they are not related to our project.

To tell git to ignore these files we will add them to a blank file entitled `.gitignore`.

Open your editor and open a new file (`File > New file`) and type:

```shell
if-statements.py
while-loops.py
```

Save that file as `.gitignore` and then run:

```shell
$ git status 
```

We see now that `git` is ignoring those 2 files but is aware of the `.gitignore` file.

### Tracking changes to files


Let's assume that we want to refactor (a fancy way of saying "change") the function `add_two_numbers` to `add_two_even_numbers` such that the function adds two even numbers but prints a warning if not both numbers are even.

## Exercise:
1. Change the file `addition.py` to look like this:

```python
# addition.py
def add_two_even_numbers(a, b):
    if a % 2 == 0 and b % 2 == 0:
        return a + b
    else:
        print("Please use even numbers.")
    
print(add_two_even_numbers(4, 6))
```

1. Save your file and confirm that git detects the change in one file.

```shell
$ git status
```

## Solution:
![](../img/modified.png)

Our file is now in the modified state, as `git status` tells us.  

![image.png](../img/to_modified.png)

To see what has been modified you need to type:

```shell
$ git diff addition.py
```
and press `q` to exit.


To "stage" the file for a commit we use `git add` again:

```shell
$ git add addition.py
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

# Exploring history

`git` allows us to visualize the history of a project and even to change it. To view the history of a repository type:

```shell
$ git log
```

This displays the full log of the project:

![](../img/git_log.png)


We see that there are 3 commits there, each with a seemingly random set of numbers and characters. This set of characters is called a "hash".

The first commit with title `adds addition script` has hash: aab73629642568b9be5ca5faa5e091ea9a629d67.

**Note** that on your machines this hash will be different, in fact every hash is mathematically guaranteed to be unique, thus it is uniquely assigned to the changes made.

Hashes can be very useful, e.g. to re-create an earlier state of the project.

## Time travel: Checking out a (previous) commit

The `git checkout` commands allows us to revert our file(s) to a state from an earlier commit.
Let's try this out and check out the commit just before we made the last change.
Find the commit hash to revert to from `git log` first. Highlight the hash and copy it (Ctrl-C). Then paste into the `git checkout` command. It's actually sufficient to take only the first 8 characters from the hash. Remember that your hash will look different from the example.

```shell
$ git checkout fbb2cd03
```

The message about "detached HEAD" means that our file(s) have now reverted to a state from an earlier commit. Any changes to our files would not be commited directy
back to our branch (more about branches further below).

The history reported by `git log` now contains only the commits before the checked out commit as you can see by running

```shell
$ git log
```

Open the file `addition.py` and confirm that it is again in the state before we changed `add_two_numbers()` to `add_two_even_numbers()`.

## Check out the tip of the branch (aka HEAD)

To go back to the "tip of the branch" (the state where we left from before checking out an earlier commit) we run

```shell
$ git checkout master
```

Confirm we are back on the master branch:

```shell
$ git status
```

Check the history:

```shell
$ git log
```

## Exercise:
1. Checkout the previous commit.
1. Confirm that you are on the targeted commit.
1. Check that the file `addition.py` contains the ancient code, i.e. before we refactored the code to handle odd and even numbers seperately.
1. Go back to the tip of the `master` branch.

# Creating branches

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

## Exercise: 
1. Create a new branch called `implement-add-odd-numbers`.
1. Confirm that the new branch has been created.
1. Switch ("checkout") to the new branch.
1. Confirm that you are on the new branch.

## Solutions:
1. Create branch
    ```shell
    $ git branch implement-add-odd-numbers
    ```  
    
1. Check branches:
    ```
    $ git branch
    implement-add-odd-numbers
    * master
    ```

1. Switch to the new branch
    ```shell
    $ git checkout implement-add-odd-numbers
    ```
    
1. Check branch
    ```shell
    git branch
    * implement-add-odd-numbers
    master
    $ git status
    ```

# Implement a feature in the new branch
While we are on this branch we are going to add a new function in the `addition.py` and that is a function that adds two odd numbers.

## Exercise:
1. Add the following code to `addition.py`:

    ```python
    def add_two_odd_numbers(a, b):
        if a % 2 != 0 and b % 2 != 0:
            return a + b
        print("Please use odd numbers.")

    print(add_two_odd_numbers(1, 3))

    ```

1. Add and commit the changes to git.
1. Checkout the master branch and confirm thate "addition.py" is in the old state.
1. Switch back to the brach `implement-add-odd-numbers` and confirm the new change has been played back.

## Solutions:
1. Open "addition.py" in your editor and apply the changes.

1. Add and commit.
```shell
$ git add addition.py
$ git commit 
```
  
1. Checkout master
```
$ git checkout master
```
    
1. List the code in a pager.
```shell
$ less addition.py
```

1. Checkout new branch.
```shell
$ git checkout implement-add-odd-numbers
$ less addition.py
    ```
        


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

### Delete feature branch 
If we are certain that the feature branch `implement-add-odd-numbers` will no longer be used, we can delete it:

```shell
$ git branch -D implement-add-odd-numbers
```

## Exercise:
1. Confirm that the feature branch is deleted.

## Solution:
```shell
$ git branch
```

## Merge conflicts and resolution
### Create a new branch *conflict* off main and switch to it
```console
$> git checkout -b conflict                                         [master]
Switched to a new branch 'conflict'
```

### Edit a file, stage and commit
```console
$> nano addition.py
```
![img](../img/2022-02-08T10-34-10.png)

#### Check status
```console
$> git status                                                       [conflict] 
On branch conflict
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   addition.py
    
no changes added to commit (use "git add" and/or "git commit -a")
```
#### Stage and commit
```console
$> git commit -a -m "Update addition.py                             [conflict] 
dquote> 
dquote> Add docstring to add_two_odd_numbers.
dquote> "
[conflict 8ccacba] Update addition.py
 1 file changed, 3 insertions(+)
```

#### Observe history
```console
$> git log                                                          [conflict] 
commit 399ffb700fb45a8e6ec12e2ebc90d5c100da6061 (HEAD -> conflict)
Author: Carsten Fortmann-Grote <grotec@evolbio.mpg.de>
Date:   Tue Feb 8 10:45:16 2022 +0100

    Update addition.py
    
    Add docstring to add_two_odd_numbers.

```


### Switch back to master 
```console
$> git checkout master                                              [conflict] 
Switched to branch 'master'
```
### Edit the same file at the same position

```console
$> nano addition.py
```
![](../img/edit_in_master.png)

### Stage and commit the change to master
```console
$> git status                                                         [master] 
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   addition.py

no changes added to commit (use "git add" and/or "git commit -a")

$> git commit -a -m "Update addition.py                               [master] 
dquote> 
dquote> Documentation for add_two_odd_numbers."
[master 3845de1] Update addition.py
 1 file changed, 1 insertion(+)
```

### Merge the *conflict* branch into master. What do you observe?
```console
$> git merge --no-ff conflict                                         [master] 
Auto-merging addition.py
CONFLICT (content): Merge conflict in addition.py
Automatic merge failed; fix conflicts and then commit the result.
```

### Open the conflicting file and observe how the conflict is marked.
```console
$> nano addition.py
```
![](../img/merge_conflict_editor.png)

### Edit the file manually (pick one version, delete the other)
![](../img/resolve_conflict.png)

```console
> git status                                                   [master|merge] 
On branch master
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   addition.py

no changes added to commit (use "git add" and/or "git commit -a")
```

### Save, exit, commit (no staging needed)
```console
$> git commit
```
![](../img/commit_message_with_conflict.png)

```console
$> git commit -a                                                [master|merge] 
[master f3d4b30] Merge branch 'conflict'
$>                                                                    [master] 
```



```python

```

