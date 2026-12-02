# fast-genetics/.github (notes for AI agents)

This repository holds the profile of the [fast-genetics](https://github.com/fast-genetics)
organisation (`profile/README.md`), which is the page shown at github.com/fast-genetics. A new
tool adds a row to its table.

It also holds the workflows that the organisation's repositories share (`.github/workflows`,
called with `uses: fast-genetics/.github/.github/workflows/<file>@main`; they run only when a
repository calls them):

* `release-version.yml`: is the version of the caller's `Cargo.toml` new, with its notes in
  `docs/releases/vX.Y.Z.md`?
* `release-publish.yml`: tag the run's commit `vX.Y.Z` and publish the release with those
  notes, attaching the run's artifacts with their checksums.

Together they make a release out of merging a pull request that raises the version (issue
fast-genetics/skills#26). A change to them reaches every repository that calls them at once:
keep them backwards compatible, and say in the pull request which repositories call them.

## What must never be written here

This repository is public, or will be made public with its whole history at once: every
commit of every branch, commit messages, branch names, release files, container images, CI
logs, and the text of issues, pull requests and their comments. A session that has worked on
a cluster or with private data knows things that must not arrive here. Before every commit,
push, issue, pull request and comment, read what you are about to write and look for:

* **Restricted data and what is derived from it:** genotypes, per-variant statistics, LD
  matrices, per-locus or per-sample results. Aggregate counts and timings of a private run
  may be reported, marked as private, if its data access agreement allows it; if you do not
  know that it does, ask.
* **What identifies an unpublished analysis:** the names of its cohorts, datasets, traits or
  studies, its dates, its design, the names of its pipeline stages, its file layout. Write
  "a private production run", not what it was.
* **Where the work ran:** the names of clusters, partitions, queues, accounts and projects,
  host names, user names, home and scratch paths, job logs and job ids.
* **Credentials:** tokens, keys, passwords, and the contents of environment variables.
* **Links into private places:** private documents, internal chats, private repositories.

Test data and examples are synthetic or public and downloadable, never a piece of private
data cut small. Validation scripts that are committed run on public data only; a script
written for a private run stays out of the repository.

If you are not sure whether something may be said, do not write it: describe it in general
terms and ask the person who directs the work. If you find that something of this kind is
already in the repository, in an issue or in a pull request, say so to that person at once,
without repeating it in a new public text, and do not rewrite history on your own.

## Where the work is tracked

* The organisation's board is https://github.com/orgs/fast-genetics/projects/1.
* Every issue of the organisation is filed in one repository,
  [fast-genetics/skills](https://github.com/fast-genetics/skills/issues), whatever tool it is
  about, and is added to the board automatically. Do not file issues in the tool
  repositories or in `.github`.
* Labels: the tool (`cojo_fast`, `susie_fast`, `skills`, `org`), `new-tool`, and what an issue
  waits for (`decision`, `needs-owner`, `needs-cluster`).
* Before starting work, read the open issues; when work is done, tick its boxes or close the
  issue and name the commit. A project board cannot be read through a repository's API, so
  an agent without access to it reads the issue list instead, which holds the same items:
  `gh api "repos/fast-genetics/skills/issues?state=open&per_page=100"`.
* The rules for contributions are in
  [CONTRIBUTING.md](https://github.com/fast-genetics/skills/blob/main/CONTRIBUTING.md), the
  method for making a tool in the
  [`port-tool` skill](https://github.com/fast-genetics/skills/blob/main/plugins/fast-genetics/skills/port-tool/SKILL.md).
