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
