# .github

Organization-wide defaults for [starling-study](https://github.com/starling-study).

GitHub uses the files in this repository for every repository in the organization that does not
have its own copy of that file.

## Layout

| Path | Purpose |
|------|---------|
| [profile/README.md](profile/README.md) | Public organization profile |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Default contributing guide |
| [SECURITY.md](SECURITY.md) | Default security policy |
| [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md) | Default pull request template |
| [ISSUE_TEMPLATE/](ISSUE_TEMPLATE/) | Default issue forms: bug, feature request, question, story, suggestion, task |

The member-only profile lives in
[.github-private](https://github.com/starling-study/.github-private).

## How the defaults apply

- **This repository must be public.** GitHub ignores the defaults and the profile while it is
  private. Nothing in here is confidential, but check before changing the visibility.
- **A repository's own file wins.** If a repository has a file of the same kind in its root, `docs/`
  or `.github/` folder, that one is used. For issue templates it is all or nothing: a repository
  with anything in its own `.github/ISSUE_TEMPLATE/` folder gets none of the defaults.
- **Not everything can be defaulted.** `CODEOWNERS`, `dependabot.yml`, `copilot-instructions.md` and
  workflows stay in each repository.

## Editing

The files here are the versions shared by most repositories in the organization. To change a
default, change it here. A repository only picks the change up if it does not carry its own copy,
so remove the per-repository copy when it has no reason to differ.
