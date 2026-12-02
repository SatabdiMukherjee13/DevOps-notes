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

PART-2

Q12. Difference Between git log and git log --oneline



git log:

Displays detailed commit history, including the full commit ID, author, date and commit message.



git log --oneline:

Displays commit history in a short, one-line format with abbreviated commit IDs and commit messages.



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

