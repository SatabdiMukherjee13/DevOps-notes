



**1. What is the difference between Git and GitHub?**



Git is a version control system used to track changes in files and manage project history. GitHub is an online platform used to store Git repositories and collaborate with others.



**2. What is a remote repository and why do we need it?**



A remote repository is a repository stored online, such as on GitHub. It helps us store our code online, share projects and access them from different computers.



**3. What is the difference between git clone and git init?**



"git clone" copies an existing remote repository to my computer.



"git init" creates a new Git repository in my current folder.



**4. What is the difference between git commit and git push?**



"git commit" saves staged changes in my local Git history.



"git push" uploads my committed changes to the remote repository on GitHub.



**5. What is the difference between git diff, git diff --staged and git diff HEAD?**



"git diff" shows changes that are not staged.



"git diff --staged" shows changes that are staged and ready to commit.



"git diff HEAD" shows all changes compared with the latest commit, including staged and unstaged changes.



**6. What is the difference between git restore filename and git restore --staged filename?**



"git restore filename" discards unstaged changes in a file and restores its previous committed version.



"git restore --staged filename" removes a file from the staging area but keeps the changes in the working directory.



**7. What is the difference between soft, mixed and hard reset? Which is dangerous and why?**



Soft reset: Removes the last commit but keeps changes staged.



Mixed reset: Removes the last commit but keeps changes unstaged in the working directory.



Hard reset: Removes the last commit and its changes from the working directory.



Hard reset is the most dangerous because it can permanently discard uncommitted changes.



**8. Why should we commit often and use clear commit messages?**



We should commit often to save our progress and make it easier to track changes. Clear commit messages help us understand what was changed in each commit.

