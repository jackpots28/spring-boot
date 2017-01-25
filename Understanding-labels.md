### status

* waiting-for-triage: Automatically added by spring-issuemaster on new issues/PRs so they can be addressed by the team.  
* ideal-for-contribution: Used on issues that are suitable for PRs. 
* waiting-for-votes: Used on issues to get feedback from the community and gauge how relevant it is. 
* waiting-for-feedback: Used on issues/PRs when a team member asks for additional information from the requester.
* feedback-provided: Automatically added by spring-issuemaster once necessary feedback is provided by the requester. 
* feedback-reminder: Automatically added by spring-issuemaster if feedback is not provided within 7 days. 
* blocked: Used on issues/PRs that are dependent on other issues being done.
* declined: Used on PRs that cannot be merged.
* duplicate: Used on issues/PRs if a similar issue/PR is open. 
* invalid: Used on issues that are not reproducible.
* on-hold: Used on issues/PRs that shouldn't be done now and need some more thought.


### priority

* blocker: Used on issues/PRs that stop us from releasing. 
* high: Used on issues/PRs that should be worked on first.
* normal: Used on issues/PRs that should be worked on after all the high priority ones in that release are done.
* low: Used on issues/PRs that are nice-to-haves in the next release.


### type

* bug: Added on issues/PRs that demonstrate incorrect/unexpected behavior.
* chore: Added on issues that do not affect user-facing behavior. Usually added on issues that make developers' lives easier or removes technical debt.
* documentation: Added on issues/PRs that add documentation or fix existing docs.
* enhancement: Added on issues/PRs that improve existing functionality.
* regression: Added on issues/PRs that indicate breaking functionality in a previous release. Typically, these must be fixed immediately.

### theme 
Themes indicate what chunk of work the issue/PR is related to and help grouping/prioritization of issues.

* actuator
* build
* configuration
* datasource
* gradle-plugin
* reactive-web
* security

Once issues have been validated by the team, they typically get a `type` and `priority` label. If any existing theme is applicable, the `theme` label is also added.
 