This page contains the details concerning the creation of the Activity Mapping for GitLab. This activity mapping is an adaptation of [ghmap](https://github.com/uhourri/ghmap) which is designed for GitHub.

This mapping aims to transform raw events from the GitLab API into a structured format that represents the activities of a user on GitLab. This mapping works as :
1. **Event-to-Action Mapping**: Maps raw events to a set of actions. This mapping is defined in a json file.
2. **Action-to-Activity Mapping**: Groups consecutive actions from the same repository into activities. This mapping is also defined in a json file.

For this project, we created two new json files: `gl_event_to_action.json` and `gl_action_to_activity.json` to adapt the mapping to GitLab. 


Moreover, ghmap code was modified to depend mostly on the json config files. This way, the mapping can be easily adapted to other platforms only by changing the json files. The modified code can be found [here](https://github.com/MrRose765/glmap).

# GitLab Activity Mapping
> Documentation:
> - [Events API \| GitLab](https://docs.gitlab.com/ee/api/events.html#target-types)
> - [Contributions calendar \| GitLab](https://docs.gitlab.com/ee/user/profile/contributions_calendar.html#user-contribution-events)
> 
To detect the actions, 3 important fields of the raw events are used:
- `action_name`: What the user did. (Ex: opened, closed, created, ...)
- `target_type`: On what the action was executed. (Ex: Issue, PullRequest, ...)
- `created_at`: When the action was done. *Format*: `ISO 8601` with milliseconds. (Ex: `2017-02-09T10:43:19.667Z`)

The mapping of each action and activity for each object type (e.g., Issue, PullRequest) is detailed on a dedicated page for each object. See all object mappings [here](#links-to-object-mappings).

## Goal of the Mapping
Overall, the idea is to define an activity as something that corresponds to a user action / a “click”. For example, when a user merges a pull request, they click the "Merge" button, and several actions are automatically triggered by GitLab, such as closing an issue, deleting the branch, etc. The goal is to group these resulting actions into a single activity to better represent the user's behavior.

However, some activities can be very repetitive and closely related. For instance, a user might comment multiple times on a pull request. In this case, we consider that the user is performing only one activity: CommentPullRequest. This grouping makes sense because the user's focus remains on the same task, and the context doesn't significantly change between individual comments—there’s minimal context switching involved.


## Comparison with GitHub Activity Mapping
The following table show the activities in common between GitHub and GitLab with their corresponding actions. `Rep` means that the action can be repeated and `Opt` means that the action is optional.

| Activities (common)  | Actions GitLab                                                                                                                                  | Actions GitHub                                                                                                |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `ManageWikiPages`    | - `CreateWikiPage` - `Opt` - `Rep`  <br>- `DestroyWikiPage` - `Opt` - `Rep`  <br>- `UpdateWikiPage` - `Opt` - `Rep`                             | - `ManageWikiPage` - `Rep`                                                                                    |
| `MergePullRequest`   | - `MergePullRequest`<br>- `PushCommits` - `Opt`<br>- `DeleteBranch` - `Opt`<br>- `CloseIssue` - `Opt` - `Rep`                           | - `MergePullRequest`<br>- `PushCommits` - `Opt`<br>- `DeleteBranch` - `Opt`<br>- `CloseIssue` - `Opt` - `Rep` |
| `CreateRepository`   | - `CreateRepository`<br>- `CreateBranch` - `Opt`                                                                                                | - `CreateRepository`<br>- `CreateBranch` - `Opt`                                                              |
| `ManageBranches`     | - `CreateBranch` - `Opt` - `Rep`<br>- `DeleteBranch` - `Opt` - `Rep`                                                                            | - `CreateBranch` - `Opt` - `Rep`<br>- `DeleteBranch` - `Opt` - `Rep`                                          |
| `ManageTags`         | - `CreateTag` - `Opt` - `Rep`<br>- `DeleteTag` - `Opt` - `Rep`                                                                                  | - `CreateTag` - `Opt` - `Rep`<br>- `DeleteTag` - `Opt` - `Rep`                                                |
| `CommentCommits`     | - `CreateCommitComment` - `Opt` - `Rep`<br>- `CreateCommitCommentWithThread` - `Opt` - `Rep`  <br>- `CreateCommitReviewComment` - `Opt` - `Rep` | - `CommentCommits` - `Rep`                                                                                    |
| `OpenIssue`          | - `OpenIssue`<br>- `CreateIssueComment` - `Opt`  <br>- `CreateIssueCommentWithThread` - `Opt`                                                   | - `OpenIssue`                                                                                                 |
| `CloseIssue`         | - `CloseIssue`<br>- `CreateIssueComment` - `opt`<br>- `CreateIssueCommentWithThread` - `Opt`                                                    | - `CloseIssue`<br>- `CreateIssueComment` - `opt`                                                              |
| `OpenPullRequest`    | - `OpenPullRequest`<br>- `CreatePullRequestComment` - `Opt` <br>- `CreatePullRequestCommentWithThread` - `opt`                                  | - `OpenPullRequest`                                                                                           |
| `ClosePullRequest`   | - `ClosePullRequest`<br>- `CreatePullRequestComment` - `Opt`<br>- `CreatePullRequestCommentWithThread` - `Opt`                                  | - `ClosePullRequest`<br>- `CreatePullRequestComment` - `Opt`                                                  |
| `CommentIssue`       | -`CreateIssueComment` - `Opt` - `Rep`  <br>-`CreateIssueCommentWithThread` - `Opt` - `Rep`                                                      | - `CreateIssueComment` - `Rep`                                                                                |
| `CommentPullRequest` | -`CreatePullRequestComment` - `Opt` - `Rep`  <br>-`CreatePullRequestCommentWithThread` - `Opt` - `Rep`                                          | - `CreatePullRequestComment` - `Rep`                                                                          |
| `PushCommits`        | -`PushCommits`                                                                                                                                  | - `PushCommits` - `Rep`                                                                                       |
| `ReviewPullRequest`  | - `ApprovePullRequest` - `Opt` <br>- `CreatePullRequestReviewComment` - `Opt` - `Rep`<br>- `CreatePullRequestCommentWithThread` - `opt`-`Rep`   | - `CreatePullRequestReview` - `Opt` - `Rep`<br>- `CreatePullRequestReviewComment` - `Opt` - `Rep`             |

Obviously, some activites can be detected only on one platform. For example, `StarRepository` is only available on GitHub. The following tables show the activities that are specific to GitLab and GitHub.

| Activities (GitLab only)     | Actions GitLab                                                                                     |
| ---------------------------- | -------------------------------------------------------------------------------------------------- |
| `UpdateRepositoryMembership` | - `JoinRepository` - `opt`<br>- `LeftRepository` - `opt`<br>- `ExpireRepositoryMembership` - `opt` |
| `ImportRepositories`         | - `ImportRepository` - `Rep`                                                                       |
| `ManageDesigns`              | - `AddDesign`-`Opt`-`Rep`<br>- `UpdateDesign`-`Opt`-`Rep`<br>- `RemoveDesign`-`Opt`-`Rep`          |
| `CommentDesign`              | - `CreateDesignComment` - `Rep`                                                                    |
| `ManageMilestones`        | - `CreateMilestone` - `Opt` - `Rep`<br>- `CloseMilestone` - `Opt` - `Rep`<br>- `DestroyMilestone` - `Opt` - `Rep`                               | 3s          |
| `CommentSnippet`             | - `CreateSnippetComment` - `Opt` - `Rep`<br>- `CreateSnippetCommentWithThread` - `Opt` - `Rep`     |
| `CreateWorkItem`             | - `CreateWorkItem` <br>- `CreateIssueComment` - `Opt`                                       |
| `CloseWorkItem`              | - `CloseWorkItem` <br>- `CreateIssueComment` -  `Opt`                                       |
| `CommentWikiPages`           | - `CreateWikiPageComment` - `Rep`                                                                  |

| Activities (GitHub only) | Actions GitHub                                                |
| ------------------------ | ------------------------------------------------------------- |
| `MakeRepositoryPublic`   | - `MakeRepositoryPublic`                                      |
| `AddContributors`        | - `AddMember` - `Rep`                                         |
| `PublishRelease`         | -  `PublishRelease`<br>- `CreateTag` - `Opt`                  |
| `ForkRepository`         | - `ForkRepository`                                            |
| `ReopenIssue`            | - `ReopenIssue`<br>- `CreateIssueComment` - `Opt`             |
| `ReopenPullRequest`      | - `ReopenPullRequest`<br>- `CreatePullRequestComment` - `Opt` |
| `StarRepository`         | - `StarRepository`                                            |

# Links to Object Mappings
- **Objects in common with GitHub**  
  - [Repositories](https://github.com/MrRose765/GitLab-Bot-identification/wiki/glmap:-Repositories)
  - [Issues](https://github.com/MrRose765/GitLab-Bot-identification/wiki/glmap:-Issues)
  - [PullRequests](https://github.com/MrRose765/GitLab-Bot-identification/wiki/glmap:-PullRequests)
  - [Commits](https://github.com/MrRose765/GitLab-Bot-identification/wiki/glmap:-Commits)
  - [Branches](https://github.com/MrRose765/GitLab-Bot-identification/wiki/glmap:-Branches)
  - [Tags](https://github.com/MrRose765/GitLab-Bot-identification/wiki/glmap:-Tags)
  - [WikiPages](https://github.com/MrRose765/GitLab-Bot-identification/wiki/glmap:-WikiPages)
- **New objects**
  - [Designs](https://github.com/MrRose765/GitLab-Bot-identification/wiki/glmap:-Designs)
  - [Milestones](https://github.com/MrRose765/GitLab-Bot-identification/wiki/glmap:-Milestones)
  - [Snippets](https://github.com/MrRose765/GitLab-Bot-identification/wiki/glmap:-Snippets)
  - [WorkItems](https://github.com/MrRose765/GitLab-Bot-identification/wiki/glmap:-WorkItems)