# Contributing to TIDED

This is the default guide for every repository in the `tided-io` organization. A repository that
has its own `CONTRIBUTING.md` follows that file, which adds the commands for its language and its
gate.

## Where a change goes

| You want to change | Repository | Its guide |
|---|---|---|
| The keeper: the CLI, the daemon, the fetch workers, discovery, the MCP server | [`tided-io/tided`](https://github.com/tided-io/tided) | [CONTRIBUTING.md](https://github.com/tided-io/tided/blob/main/CONTRIBUTING.md) |
| A reader, a driver or a search adapter | [`tided-io/tided-plugins`](https://github.com/tided-io/tided-plugins) | [CONTRIBUTING.md](https://github.com/tided-io/tided-plugins/blob/main/CONTRIBUTING.md) |
| The browser driver | [`tided-io/tided-browser`](https://github.com/tided-io/tided-browser) | [CONTRIBUTING.md](https://github.com/tided-io/tided-browser/blob/main/CONTRIBUTING.md) |
| A wire contract or a fixture | [`tided-io/tided-spec`](https://github.com/tided-io/tided-spec) | [CONTRIBUTING.md](https://github.com/tided-io/tided-spec/blob/main/CONTRIBUTING.md) |
| The site at `tided.io` | [`tided-io/tided.io`](https://github.com/tided-io/tided.io) | this guide |
| The Homebrew tap | [`tided-io/homebrew-tided`](https://github.com/tided-io/homebrew-tided) | this guide |

## Before you write code

Open an issue first for anything that changes behaviour. A change to a subsystem starts as a short
specification, so the argument happens over a page of text and the code that follows is small.
A fix to a typo, a broken link or a step in a guide that did not work needs no issue.

## The rules every repository shares

1. **A local gate.** No repository carries a hosted workflow. Where a repository has a gate script,
   run `sh hack/ci.sh` before you open or update a pull request. The site, the Homebrew tap and
   this repository have none. For those, say in the pull request how you checked the change: the
   page opened in a browser, or the formula installed from your branch.
2. **Conventional Commits.** `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci` or
   `chore`; the scope is the package or directory changed; an imperative lowercase subject of at
   most 72 characters; one change to a commit.
3. **Sign-off.** Sign every commit with `git commit -s` under the
   [Developer Certificate of Origin](https://developercertificate.org/). Stage by explicit path and
   add no co-author or attribution trailers.
4. **Clean room.** Write from public sources with a URL, or from your own tests. No private URLs,
   credentials or third-party proprietary code, and no partner, sponsor or employer names. People
   are referred to by handle.
5. **The name.** Write **TIDED** in prose. Lowercase `tided` is for what a computer reads: commands,
   file names, module paths, repository slugs and `tided.io`.

## Pull requests

Say what changed and why, the gate you ran and its result, and anything you did not run and why.
Every number in a pull request has a command behind it. A maintainer reviews and merges; see
[GOVERNANCE.md](https://github.com/tided-io/tided/blob/main/GOVERNANCE.md) for how decisions are
made.

## Security

Report a vulnerability in private. [SECURITY.md](SECURITY.md) says how.
