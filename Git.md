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

![click the drop down and then "mark as draft"](res/open-as-draft.jpg)

You should have a discriptive title and comment.

Now, this pull request page has a lot of information on it.
The most important is the `conversation` tab, which has all sorts of imformation, listed in chronological order top to bottom.

There are comments, which anyone can make. You should make an inital comment describing the feature or bug you are fixing by filling out the comment section when creating the pr.

![An inital comment](res/inital-comment.jpg)

Commits made will also be shown on this thread, looking like this:

![first commit](res/first-commit.jpg)

The `E` here is the commit message, so make sure to make it something descriptive and not a letter!

The `Verified` tag means I signed my commit, which doesn't really matter. Don't worry about it.

The `087d6dd` is the *commit-hash*. This is just an indentifier for the commit, and is used more in the command-line tool then any GUI program.

Now, other people can comment on this pr draft and offer their advise. Sometimes, people will tell you something in real life, and then comment a summery of what they said so it's documented. Here's an example (pretend that `(someone else)` is someone else)

![notheu](res/zyx.jpg)

Here, `(someone else)` offered their input on the feature and the current code base. Then, the author `(me)` commented that they agree, and that they would add it.

You can then see the commit with the message `"added xyz"` after that comment, showing that I did infact add it. If anyone wanted to see what exactly those changes meant, they could click on the commit (on the message part, percisly) and GitHub will show you the diff - the lines added in that commit. Here's that for this commit:

![notheu](res/zyx2.jpg)

Git makes it *so* easy to keep track of changes across time, and it can be a very powerful tool.

Now, if you notice, at the top of the page is a big `#1`.
Each pull request gets it's own unqiue number.
If you put `"#1` in any commit message, or any comment, or any anything on GitHub (okay, not everything) it'll pop up on the conversation tab as well! For example:

![no u](res/careful.jpg)

As you can see, this is a fantastic way to keep track of progress.
Many things on GitHub are clickable, to show all the conections that are made during development.

Once you think it's good, you should open it for review.

![review](res/review0.jpg)

If there are merge issues, you will need to fix them.
Here is the example page of a merge conflict:

![review](res/review1.jpg)

Click `Resolve Conflicts` to fix the issues.
You'll be presented with a list of files,
each file containing two versions of the file.

Continuing our README.md example:

![review](res/review2.jpg)

You want to fix up the file until it's how you want it.

For example, I want both changes, so I'll do:

![review](res/review3.jpg)

As a general rule, anything with `=====` or `>>>>>` or `<<<<<` is probably git-added and needs to be removed.

You can see at the top it says

![review](res/review4.jpg)

This means that what you fix will be commited to the `feature-A` branch, but if you wanted to merge it into master, the merge would go perfectly, because `feature-A` has all the new features of `master`.

![review](res/review5.jpg)

You can see that I merged `master` into `feature-A`, so that when I merge `feature-A` into `master` it will go very smoothly and not cause any issues. 

Now, you need to be reviewed by other members of the programming team.
Tell the people around you in person that you have a new pull request ready to be reviewed - we encourage everyone who has a free minute to look over it and see if there's anything that can be improved.

If you get feedback that tells you to improve something, you should improve it and then ask again. Make sure to test the code after every addition. None of this is personal, we want you to both A) learn and B) submit the best possible code to our robot. Sure, your code may run, but why not make it better?

We encorage every member to peer review code. Pull requests need at least 2 approved reveiws to be merged into master, and one of them must be a lead. I want everyone to review code, as it'll help your skills as a programmer and improve our codebase. Don't be afraid to ask "why did you do X instead of Y" - sometimes, that'll lead to us adopting Y instead of X because Y is better, or you'll learn more about X and Y and different design decisions in that conversation. 


## Base Commits

Every so often, the software team should come together to a single point.
This should be a single commit on `master`, and at this point there is no code left unfinished in the git branch tree.
Once we are here, we can preform whole-project refactors and other whole-codebase changes.
It also lets us all branch off the same place, centering the project around a common origin,
so no branches get horribly out of sync