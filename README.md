# burroaktoolinc/.github

Organization-wide defaults for Burr Oak Tool's GitHub repositories.

GitHub uses a file from this repository for any burroaktoolinc repository that does not have its own file of that type:

| File | Used for |
| --- | --- |
| `SECURITY.md` | How to report a security problem |
| `CONTRIBUTING.md` | Branches, commits, signing and pull requests |
| `.github/pull_request_template.md` | The body of every new pull request |
| `.github/ISSUE_TEMPLATE/` | Bug report and feature request forms |
| `profile/README.md` | The organization's public profile page |

A repository that needs something different adds its own file, which then replaces the default for that repository only. Issue templates are all-or-nothing: a repository with any file in its own `.github/ISSUE_TEMPLATE/` uses none of these.

This repository is public, as GitHub requires for these defaults to apply. Nothing internal goes here: no hostnames, server or database names, credentials, or internal processes.
