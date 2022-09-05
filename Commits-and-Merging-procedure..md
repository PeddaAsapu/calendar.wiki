Welcome to the calendar wiki!

Commits and Merging Procedure to follow :

When working on any feature, Get the latest code from "uat" branch. 
Move to uat branch in local and pull. "git pull"

and then create a branch by taking uat as base branch.

Branch naming suggestions. (Feature name or Issue<num> or Feature-<feauture_name> etc which ie meaningful).

After testing locally and after pushing to the feature branch, create a pull request to pull from feature branch to uat branch. 

Then the actual testing should be done in UAT. and then we merge UAT with production.

Main branch should be updated periodically with the production code. It just acts as back-up.