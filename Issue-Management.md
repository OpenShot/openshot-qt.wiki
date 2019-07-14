The following document describes the issue management approach used by OpenShot developers to manage the hundreds of issues we receive. OpenShot users far out number our developers, and the goal of this approach is to keep things simple, organized, and easy for both users and contributors.

## Goals
   - High-quality, useful issues
   - Organized, labeled issues
   - No duplicate issues
   - Increased visibility for "hot" issues (affecting a large # of users)

## Basic Labels
   - **Bug** (A reproducible issue which is clearly broken)
   - **Duplicate** (Contains the same bug or enhancement of an existing active issue)
   - **Enhancement** (An idea, wish, or feature request)
   - **Invalid** (A low-quality or non-reproducible issue, lacking specifics, logs, and/or steps to reproduce)
   - **Question** (A request for information or instructions)

## Additional Labels
   - **Help Wanted** (A high-quality, well understood, and very fixable issue. **Perfect for new contributors**)
   - **Hot** (A high-quality issue which affects more than 3 users)
   - **Bounty** (A high-quality issue which OpenShot Studios is willing to offer a cash payment for a solution. This tag is only valid if added by [Jonathan Thomas](github.com/jonoomph), and details of the bounty are included in the comments of the issue.) 

## Use Milestones (for each release)
Milestones are used to track issues targeted for each release. All issues and pull requests fixed in a release cycle, should be targeted for the current milestone. This helps keep track of what was completed in each release, and is also useful for planning future releases.
   - v2.4.1
   - v2.5.0
   - v3.0

## Report a Bug
To help improve the quality of GitHub issues reported, we have created a new bug reporting website: https://www.openshot.org/issues/new/. This website helps search for duplicate issues, uploads and searches log files for clues, and helps format the GitHub issue.

## Workflow: 
 - User opens Issue on [openshot.org](openshot.org/issues/new/) or [GitHub](github.com/OpenShot/openshot-qt/issues)
   - Issues created using GitHub Issue Templates are auto-labeled "Bug", "Enhancement", or "Question", corresponding to the template chosen
   - Issues created from openshot.org, or by a user who bypasses the templates, are initially unlabeled
 - Developers scan daily for "New" issues
   - Add or correct Bug/Enhancement/Question label if needed
   - or Add comment and mark as 'Invalid' (Close issue)
   - or if there are no steps to reproduce or no log file, mark as 'Invalid' (Close issue)
 - Fix bug, create new branch, share PR, merge into develop branch
 - Assigned to Milestone (for tracking purposes)
 - Mark bug as Closed