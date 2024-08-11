# Introduction to Version Control with GIT

## Introduction

**Version control** is a system which:

- records all files that make up a project (down to the line) over time
- tracks their development
- provides the ability to recall previous versions of files.
- facilitates collaborative editing of files by different parties. 

This type of system is essential for ensuring reproducibility of scientific research

Why should I care about version control? Probably most of us have at some point in their career (some earlier, some later) come across as situation where they had to write document that evolved over time.It starts out simple, than more and more content comes in, often content needs to be reorganized, certain parts will be deleted or moved to other places. Changes introduced are reverted and changed in a different way etc. More often than not one wishes to travel back in time to an earlier stage in the history of the project. 

There are a number of popular tools for version control, the particular tool we will use is **git**.

A "poor man's version control" system is shown in this directory listing:

```shell
ls ~/poor_VC

paper_final.tex         paper_v2_richard.tex
paper_really_final.tex  paper_v2.tex
paper.tex               paper_v3_with_richards_comments.tex
paper_v1.tex
```

GIT does away with different file names for different versions. You will always see the same filename in your projects directory. Git will save snapshots of all (tracked) files on request and you will be able to navigate back an forth through the history that any tracked file went through. Moreover, you *branch* off
to test a new idea, switch back to the original branch (called the *master*) and merge branches that you or a collaborator created. One such git workflow is depicted below:

![image.png](https://git-scm.com/book/en/v2/images/basic-merging-2.png)

Source: https://git-scm.com/book/en/v2

In this example, the developer started to work on a file and created three snapshots (*commits* in git-speak): C0, C1, C2. She then wants to try out a new, highly experimental feature that she is not sure if it will break the code. So she creates a new branch (iss53) and commits C3 to it.
Then, she reckognizes that something must be changed in the main line of development, so she switches back to the master branch and commits C4.
Again back to the feature branch *iss53* and commit C5. At this point, she wants to integrate the new feature from branch *iss53* into the *master* branch. The merge
point becomes a new *commit*, C6. And so forth. At no point did she have to rename or backup her files, everything is handled by git.

The git version control system can be thought of as a iterative workflow where paper documents move between various places:

![git cycle](https://git-scm.com/book/en/v2/images/lifecycle.png)

- The modified state: The document is on our desk before us and we edit (write) it.
- Staged: When our task on the document is done or we have to work on sth else, we put the file into a shelf that has a label "Keep" on it. It can be thought of as a stash of documents that we need to keep within reach but are not actively working on it. From that stash, we can easily pull the document back to our desk and continue working on it.
- Committed: At some point, we would like to take a snapshot of the document, so we can re-open precisely the current state at a later point in time. In a paper world, we would take the stash of documents to the copy machine, make a copy from each document and put the copy into a file cabinet, tagged with a date, our name, and a remark telling us what the change of this copy with respect to the previous copy is. The original document is now in a "unmodified" state (with respect to the last backup copy). 

We then take the document back to our desk and continue working on it: It is then again in the "modified state".

![track.png](attachment:45115b50-2b53-4463-a3d5-41d7e6ae80bc.png)


```python

```
