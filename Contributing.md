# Setting up the repository

To contribute to SASKTRAN2, start by creating a fork of the main repository.  Go to https://github.com/usask-arg/sasktran2 and press the fork button on the top right.  This will create a copy of the repository in your local Github namespace.

Your new fork will open and then you can clone the forked repository.  The command will look something like

```
git clone git@github.com:YOURUSERNAME/sasktran2.git
```

# Developing a feature

To create a new feature, you should work on a feature branch.  Ideally each branch is isolated to a single feature.  You can make a new branch with

```
git checkout -b shiny-new-feature
```

which will then create a new branch with the name `shiny-new-feature`.  The branch only exists on your local fork.
Don't worry about how many commits you make to the branch or how messy they are, when it is time to merge the branch into
the main repository all of the commits will be squashed into a single one and you will have the opportunity to write a new
description.

# Creating a pull request
Once you have made a commit to your branch and pushed the changes to your fork, you are ready to make a pull request.  This can
be done from the `pull requests` page on the main repository.  If your pull request is still a work in progress, prepend the title with `WIP:`

In addition to the feature, we require that all pull requests contain tests for the feature (if applicable), as well as updates to the documentation (if applicable)