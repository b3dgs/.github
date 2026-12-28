# Instructions for AI agents

This repository holds the profile page of B3DGS on GitHub, [`profile/README.md`](profile/README.md): the list of its projects. Codex
reads this file directly, Claude Code through [`CLAUDE.md`](CLAUDE.md).

## Rules

- All content is English: documentation, commit messages, pull requests and issues. A request in another language is
  translated before anything is written.
- GitHub applies some files of this repository to every other `b3dgs` repository that has none of its own:
  `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, `GOVERNANCE.md`, `FUNDING.yml`, the templates of issues,
  discussions and pull requests. Add or change one only when the owner asks for it, and name in the pull request the
  repositories it reaches. `AGENTS.md` and `CLAUDE.md` are not among them: they hold for this repository only.
- A project of the profile page has a public repository, a one-line description that agrees with its README, and
  stands in one section. Check each link before a commit.

## Working method

- Read the files a task concerns before proposing a change, and implement only the requested scope. Search before
  reading, never read a whole log: send it to a file and look for the failing lines.
- Do not invent a behavior, a public API or a dependency. Ask when a point is undefined; when nobody can answer, take
  the choice that is easy to undo and state it in the report.
- No build checks this repository: read the rendered page and open its links.
- A document states the present, without a date or an account of what was done: git keeps the history. Documents that
  disagree, with each other or with a tested behavior, are a defect: fix it in the same pull request or report it.
- When branches of several sessions target `main` at once, they land one at a time: a finished branch says that it is
  ready, names the shared files it touches and holds its pull request until the coordinator (the owner, or the session
  that started the others) gives it the turn. It then merges `main` in once, runs the checks once, lands and says so.
  A job without a runner does not hold the queue: another branch goes first.

## Commits and pull requests

The convention of lionengine: commit messages and pull request titles follow [Conventional Commits
1.0.0](https://www.conventionalcommits.org/en/v1.0.0/), `<type>(<scope>): <description>`. A pull request is
squash-merged, so its title becomes the commit message of the default branch.

- Type: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `ci` (workflows), `chore` (anything
  else that changes no behavior) or `revert` (the body names the commit).
- Scope, optional: `profile` or `agents`; none for several.
- Description: English, imperative, lower case first letter, no final period, 72 characters at most for the whole
  line.
- A change that breaks another repository takes `!` before the colon and a footer `BREAKING CHANGE: <what changes and
  how to migrate>`.
- One commit, one type, signed. Never mix a functional change and a mass reformatting.
- One branch from `origin/main` and one pull request into `main`, one reviewable change.
- Merge: this repository has no workflow, so no check starts an automatic merge. An agent squash-merges its own pull
  request without asking once it has no conflict and no review comment left open. Never merge a pull request you did
  not open unless asked.

## End of task

Report: the changes, the files added or changed, the links checked, and the questions left open. Never claim a check was
run if it was not.
