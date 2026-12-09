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
* `bump-dependents.yml`: after a release of a repository whose crates others pin by tag
  (fast_core, plink_fast), a pull request in every repository of the organisation that pins
  an older tag: the tags and `Cargo.lock`, with a table of what changed in the crates that
  repository uses. The dependents are found by looking at every repository, so a new tool
  needs no set-up. It needs the organisation's secret `BUMP_TOKEN` (a token that may write
  contents and pull requests in the organisation's repositories); without it the job says so
  and does nothing. It can also be started by hand here. The rule it serves is in
  CONTRIBUTING.md of fast-genetics/skills, "Raising a pin".

The first two together make a release out of merging a pull request that raises the version (issue
fast-genetics/skills#26). A change to them reaches every repository that calls them at once:
keep them backwards compatible, and say in the pull request which repositories call them.

## What must never be written here

This repository is public, with its whole history: every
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

## Contributing, and where the work is tracked

The organisation's rules are written in one place and hold here:
[CONTRIBUTING.md of fast-genetics/skills](https://github.com/fast-genetics/skills/blob/main/CONTRIBUTING.md).
Read it before starting work: where issues are filed and how work is tracked, who merges a
pull request (the rule differs for members of the organisation and for contributors from
outside), and the bar a tool must meet. The method for making a tool is the
[`port-tool` skill](https://github.com/fast-genetics/skills/blob/main/plugins/fast-genetics/skills/port-tool/SKILL.md).
