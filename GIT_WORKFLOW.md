# Git Workflow

## Overview
This project follows a feature-based Git branching workflow to organize development and maintain stable code.

## Branch Structure

### Main Branch
Contains stable and completed project changes.

### Dev Branch
Used for integrating and testing development work before release.

### Feature Branch
Used to develop individual features independently.

## Development Process

1. Create a feature branch from the dev branch.
2. Make changes and test them.
3. Stage and commit the changes.
4. Push the feature branch to GitHub.
5. Create a Pull Request from feature to dev.
6. Review and merge the Pull Request.
7. Create a Pull Request from dev to main.
8. Review and merge the changes into main.

## Pull Requests
Pull Requests allow developers to review proposed changes before merging them into another branch.

## Merge Conflicts
Merge conflicts occur when Git cannot automatically combine changes. They can be resolved by editing the affected files, staging the resolved files, and completing the merge.

## Version Tagging
Git tags identify important points in repository history, such as software releases.

## Conclusion
This workflow improves collaboration, code organization, change tracking, and project stability.
