
# Assignment 2 – College Fest Website
## Git Branching and Merging

### 1. Which merges were Fast-forward and which were 3-way?

The schedule branch was merged using a Fast-forward merge because the main branch had not changed after creating the schedule branch.

The registration and sponsors branches were merged using 3-way merges because the main branch had new commits while these feature branches were being developed.

I identified the Fast-forward merge through Git's output and the 3-way merges through the merge commits and branching graph.

### 2. What does HEAD point to normally, and what changed in step 7?

Normally, HEAD points to the current branch, such as main. It indicates the current commit of that branch.

In step 7, when I used git checkout with my first commit hash, HEAD entered a detached HEAD state and pointed directly to that commit instead of a branch.

Making commits in detached HEAD is risky because those commits are not automatically attached to a branch and may become difficult to find later.

### 3. Why did git branch -d refuse to delete experiment/dark-theme?

Git refused to delete experiment/dark-theme because it contained a commit that had not been merged into main.

The command git branch -d protects unmerged work from accidental deletion.

Using git branch -D would be the wrong choice when the branch contains important work that has not been merged or backed up.

### 4. Difference between git switch and git checkout?

git switch was introduced to provide a simpler and safer command specifically for switching branches and creating branches.

git checkout can switch branches, restore files and move HEAD to a particular commit.

Therefore, git switch is easier to use for normal branch operations.

### 5. Why are feature branches safer?

Feature branches allow team members to work on different website features independently.

The schedule, registration and sponsors pages can be developed without directly changing the main branch.

Changes can be checked and tested before merging into main.

This reduces conflicts and helps keep the live college fest website stable.
