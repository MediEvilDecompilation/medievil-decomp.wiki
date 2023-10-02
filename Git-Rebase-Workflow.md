## What is a Git Rebase Workflow
A Git rebase workflow is a strategy for managing changes in a Git repository that involves incorporating changes from one branch into another by reapplying the commits from the source branch onto the target branch. This creates a linear history and helps keep the commit history cleaner. It's commonly used for feature branches to keep the main branch up to date with the latest changes.

## How do I do this?

    Fork the Repository:
        Go to the GitHub page of the repository you want to contribute to.
        Click the "Fork" button on the top right. This creates your own copy of the repository under your GitHub account.

    Clone Your Fork:
        On your GitHub profile, open the forked repository.
        Click the "Code" button and copy the URL of your forked repository.
        Open your terminal and use git clone followed by the copied URL to create a local copy on your computer.

    Create a New Branch:
        Use git checkout -b new-feature to create and switch to a new branch (replace "new-feature" with your branch name).

    Make Changes:
        Make the desired changes to your code in the new branch.

    Commit Changes:
        Use git add to stage your changes.
        Use git commit -m "Description of your changes" to commit your changes to the branch.

    Push Changes to Your Fork:
        Use git push origin new-feature to push your changes to your fork on GitHub.

    Create a Pull Request (PR):
        Go to your fork's GitHub page.
        Click the "Pull Requests" tab and then "New Pull Request."
        Choose the base repository (the main repository you want to merge your changes into) and the base branch (often "main" or "master").
        Choose your fork's branch as the compare branch (the branch with your changes).
        Add a title and description for your PR and then click "Create Pull Request."

    Rebase Your Changes (Git Rebase Workflow):
        If your PR falls behind the main repository due to other changes, you can update your fork with the latest changes from the main repository:
            Add the main repository as a remote using git remote add upstream <main-repo-URL>.
            Fetch the latest changes from the main repository with git fetch upstream.
            Switch to your branch with git checkout new-feature.
            Use git rebase upstream/main to rebase your changes onto the latest main branch.
            Push the rebased changes with git push origin new-feature --force.

    Review and Merge:
        Your PR will be reviewed by project maintainers.
        If approved, it can be merged into the main repository.