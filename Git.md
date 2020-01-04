# Git - A Distributed Version Control System

Proper usage of version control makes developing software - especally in a team - much, much more effective. Git is a powerful piece of software and is the foundation of how we organize our work. 

There are published methologies, such as
[Git Flow](https://www.gitflow.com/),
[Github Flow](https://guides.github.com/introduction/flow/)
[Trunk-Based Development](https://paulhammant.com/2013/04/05/what-is-trunk-based-development/), etc.
All of those work well on different types of projects.
As a highschool robotics team, with requirements that are different then many libraries and websites, we'll be following the guide specified below, which takes insperation from all of the 3 examples listed.

#### Here's a crash course on how git works, though, first:

Code is organized as a series of "commits".
Each commit has data on what was lines were added/removed,
and some metadata like author, a description/message, timestamp, etc.

Commits are arranged in a linear fashion along branches.
A branch is just a list of commits.
The most common branch is `master`.

Here's an example `master` branch:
```
master: [a] -> [b] -> [c] -> [d]
```
Here, each `[square]` represents one commit, and the letter is the identifier, or the message.
If, in this example, you said "what is the code at [d]", you would get the answer by starting with commit [a], applying the changes made in [b] to that code, then applying the changes in [c], and then finally [d].
Remember, each commit stores the *changes* made, not the current state of the codebase.

Now, you don't always want to work while "on" the `master` branch. For this codebase, no one will ever commit directly on the master branch. Instead, you create a new *branch* with a descriptive name of what you want to work on. Let's say, `feature-A`.

Now, you need to branch of at a set point in time, you can't do it in a void. Most of the time, you'll branch off and create a new branch from the latest commit on `master`. If we go back to our example,
```
master: [a] -> [b] -> [c] -> [d]
                               \
feature-A:                      \->[e]
```
We made a new branch, `feature-A`, and added one commit to it, [e].
Now, `master` and `feature-A` are different - but that's ok! That's good, even.

This is the time to create a new *pull request*. A pull request, or PR for short, is basicly a request for your code to be merged back into the `master` branch. You should open it a draft as soon as possible.

You want to make a draft, not a full request, if you aren't done with your code yet. You should always make the pr after your first commit, and you really shouldn't be done after just one commit, most of the time.

![click the drop down and then "mark as draft"](wiki/res/open-as-draft.jpg)