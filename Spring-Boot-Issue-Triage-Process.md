Spring Boot uses github for tracking issues and pull requests. We recieve tons of bug reports, enhancement requests and pull requests from the community. Over the past few months we've reorganized the way issues are triaged and assigned to milestones. 

### Why did we do this?

Previously, once an issue was triaged as a valid bug or enhancement, it would be assigned to a concrete milestone. We noticed that this would often lead to piling of issues for the next release, putting a lot of pressure on the team to get those issues done before the release. Given an unrealistic number of issues in the milestone, issues were often moved to the next milestone and then the next. The issue tracker didn't always reflect a realistic view of what would make it to the next release which wasn't ideal for people relying on the issue being there in the next release. 

### What's different?

The new process tries to streamline the issue triage process by assigning issues to a concrete milestone only once they are completed. When an issue is first triaged and identified as a bug or enhancement, the milestone it gets assigned to depends on the branch that we're going to fix the issue on. The milestones that an issue can be assigned to include the following:

- 1.5.x: Set of issues that we want to solve in the 1.5.x line. Typically, this will include bugs, regressions and documentation updates.

- 2.0.x: Set of issues that we want to solve in the 2.0.x line. Typically, this will include bugs, regressions and documentation updates.

- Backlog: Set of issues that we want to solve in the next feature release. Currently, this is for issues for the 2.1 release. 

- Icebox: Set of issues that we want to solve in a future release.

Completed issues from these milestones will make their way to the next release corresponding to that milestone.  

#### Labels
When an issue is triaged, we also assign some labels to it. Our labels are divided into four categories:

##### Status

- waiting-for-triage: Automatically added by spring-issuemaster on new issues/PRs so they can be addressed by the team.
- waiting-for-votes: Used on issues to get feedback from the community and gauge how relevant it is.
- waiting-for-feedback: Used on issues/PRs when a team member asks for additional information from the requester.
- feedback-provided: Added by spring-issuemaster once necessary feedback is provided by the requester.
- feedback-reminder: Added by spring-issuemaster if feedback is not provided within 7 days. If no feedback is provided within 2 weeks, the issue is automatically closed.
- blocked: Used on issues/PRs that are dependent on other issues being done.
- declined: Used on PRs that cannot be merged.
- duplicate: Used on issues/PRs if a similar issue/PR is open.
- invalid: Used on issues that are not reproducible.
- on-hold: Used on issues/PRs that shouldn't be done now and need some more thought.
- ideal-for-contribution: Used for issues that are suitable for PRs.

##### For

- external-project: Added on issues that correspond to a different project and should be raised there.
- merge-with-amendments: Added on PRs that should be merge but with additional changes.
- stackoverflow: Added on issues that are questions and not bug reports or enhancement requests. 
- team-attention: Added on issues to gather input from other team members.

##### Type

- bug: Added on issues/PRs that demonstrate incorrect/unexpected behavior.
- task: Added on issues that do not affect user-facing behavior. These are usually internal changes.
- documentation: Added on issues/PRs that add documentation or fix existing docs.
- enhancement: Added on issues/PRs that improve existing functionality.
- regression: Added on issues/PRs that indicate breaking functionality in a previous release.
- blocker: Added on issues/PRs that block the next release.  
- dependency-upgrade: Added on issues/PRs that involve upgrading to a new version for a dependency.

##### Theme

Themes indicate what chunk of work the issue/PR is related to and help grouping/prioritization of issues. Every feature release tends to have a different set of themes.  
