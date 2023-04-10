# Welcome to the Sandbox wiki!

## Purpose of this repo:

Recap of git basics, gradle setup and what needs to be committed, done to create a new grade project in IntelliJ commit it to GitHub and hopefully be able for someone else to reuse the approach.

1. Create a local repo
2. Configure user, email in git. 
3. Create the repo in GitHub, fix a personal access token and use it for the project.
4. Commit and push to the remote repo in Github

## Main takeaway 

- In the project Everything from the gradle folder and down should be committed to the repo.
Exclude: build and "." folders. 

### Configuration issue
[main (root-commit) XCVCCX] adding all gradle structure
 Committer: XXXX XXXXX
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

### Git commands
- Needed to exclude some files in the .gitignore files and trained on useful git commands:
Git: init, add, commit, push, rm -f "filename" to remove from staging etc. 
 Encountered the PAT issue and resolved it with help from the links below

Added remote repo: git remote add origin https://github.com/enfl333/Sandbox.git
git push -u origin main

- Minor sync issue with IntelliJ on Git, restart fixed it.

Useful links
https://stackoverflow.com/questions/46941346/how-to-know-the-git-username-and-email-saved-during-configuration
https://stackoverflow.com/questions/68775869/message-support-for-password-authentication-was-removed-please-use-a-personal


