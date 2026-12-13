a) Q1. Why is a commit history useful when maintaining software? Give one concrete maintenance
situation (for example finding when a bug appeared) and refer to your own commits.

A commit history helps maintain software by showing what changed and when, so that we can trace a bug to the change that introduced it. If a feature worked before but now fails, we can compare earlier commits to narrow down the first failing version.


b) Q2. Explain the difference between Git and GitHub, using your two repositories (the exercise
repository and scm-lab-evidence) as examples.

In the exercise repository, the scm-lab-evidence is a Git repository managed by Git, while GitHub is a website with tools for repositories and allows sharing them. 

c) Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing
main directly. What risk does this reduce?

Using a separate branch and pull request reduces the risk of untested or faulty changes reaching main directly. 

d) Q4. State which of your commands changed only your computer and which changed GitHub.

git add and git commit affect the local repository while git push uploads commits to the remote repository

| Concept | Explanation  |
|---|---|
| Commit | A commit saves a snapshot of my changes together with a short message, so I can return to it later. |
| Branch | A branch is a separate line of work, so I can make changes without affecting the main branch. |
| Pull request | A pull request asks for the changes in one branch to be added to another branch after they have been checked. |
| Merge conflict | A merge conflict happens when two branches change the same part of the same file, so Git cannot decide which version to keep. |
| Code review | A code review is when another person checks my changes and gives comments or approval before they are merged. |


I used the Git command line (Terminal) to do this work. I used commands like git config, git remote add origin, git remote -v, git add, git commit and git push. I used the GitHub website for the pull requests and reviews.
