PART 1

Q3: Git Status and Git Log



What I observed:



1\. "git status":

&#x20;

&#x20;  - I am on the main branch.

&#x20;  - My branch is up to date with origin/main.

&#x20;  - Nothing to commit; working tree clean.



2\. "git log --oneline":

&#x20;

&#x20;  - It displayed one existing commit.

&#x20;  - Commit ID: "335c073"

&#x20;  - Commit message: "Initial commit"

&#x20;  - HEAD, main and origin/main point to the same commit.



Q4: Git remote -v



origin  https://github.com/SatabdiMukherjee13/DevOps-notes.git (fetch)

origin  https://github.com/SatabdiMukherjee13/DevOps-notes.git (push)



PART 2



Q12. Difference Between git log and git log --oneline



git log:

Displays detailed commit history, including the full commit ID, author, date and commit message.



git log --oneline:

Displays commit history in a short, one-line format with abbreviated commit IDs and commit messages.



Q15: Difference Between git diff and git diff HEAD



\- "git diff": Shows unstaged changes in the working directory.

\- "git diff HEAD": Shows all changes compared with the latest commit, including staged and unstaged changes.





Q16: Difference Between Three Diff Commands



\- "git diff": Shows unstaged changes.

\- "git diff --staged": Shows staged changes.

\- "git diff HEAD": Shows all changes compared with the latest commit.



What I observed:



\- "git diff" showed no output.

\- "git diff --staged" showed the three added lines.

\- "git diff HEAD" also showed the three added lines.



reason- the changes were staged using git add git-notes.txt.





Q17: Difference Between Three Diff Commands after adding one line



\-git diff - Displayed the newly added line because it was not staged.



\-git diff --staged - Displayed only the previously staged changes.



\-git diff HEAD - Displayed both the previously staged changes and the newly added unstaged line.



reason- I added one more line to git-notes.txt after staging the previous changes. Since I did not run git add again, the new line remained unstaged. Therefore, git diff showed the new line, while git diff --staged showed only the previously staged changes.



Q23: Soft Reset: Run git reset --soft HEAD\~1. Where did the change go?



Answer: After using "git reset --soft HEAD\~1", The last commit (Line C) was removed from the commit history, but its changes are still in the staging area. The changes are not lost.



Q25: Mixed Reset: run reset HEAD\~1. Where is the change now?



Answer: After using "git reset HEAD\~1", the last commit was removed from the commit history. The changes are now in the working directory and are unstaged. The changes are not lost.



Q26: Hard Reset: run git reset --hard HEAD\~1. Is the last line still in the file?



Answer: No. The last line (Line C) is no longer in the file because the hard reset removed the last commit and its changes.





PART 4

Q33:



1\. git config



What it does: Sets Git username and email.



Example: "git config --global --list"



What I observed: My Git username is Satabdi Mukherjee and my email is mukherjee13satabdi@gmail.com.



2\. git init



What it does: Creates a new Git repository.



Example: "git init"



What I observed: Git initialized a new repository.



3\. git clone



What it does: Copies a remote repository to my computer.



Example: "git clone https://github.com/SatabdiMukherjee13/DevOps-notes.git"



What I observed: My GitHub repository was copied to my computer.



4\. git status



What it does: Shows the current status of files.



Example: "git status"



What I observed: I saw which files were modified, staged or untracked.



5\. git add



What it does: Moves changes to the staging area.



Example: "git add ."



What I observed: My changed files were staged for commit.



6\. git commit



What it does: Saves staged changes in Git history.



Example: "git commit -m "Add notes""



What I observed: A new commit was created.



7\. git log



What it does: Shows the commit history.



Example: "git log --oneline"



What I observed: I saw the commit history in short format.



8\. git diff



What it does: Shows changes that are not staged.



Example: "git diff"



What I observed: I saw differences between the modified file and the last committed version.



9\. git restore



What it does: Discards unstaged changes in a file.



Example: "git restore filename"



What I observed: The file returned to its previous committed version.



10\. git reset



What it does: Moves the current branch to an earlier commit.



Example: "git reset --soft HEAD\~1"



What I observed: I learned how soft, mixed and hard reset affect changes.



11\. git remote -v



What it does: Shows connected remote repository URLs.



Example: "git remote -v"



What I observed: I saw the GitHub remote URL for fetch and push.



12\. git push



What it does: Uploads local commits to GitHub.



Example: "git push origin main"



What I observed: My local commits were uploaded to GitHub.

