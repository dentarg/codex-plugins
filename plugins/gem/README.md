# gem

Ruby gem helpers for Codex.

## Install

```sh
codex plugin marketplace add 84codes/codex-plugins
codex plugin add gem@84codes
```

Start a new Codex session after installation so the bundled skill is loaded.

## Use

Ask Codex to use the skill and name the gems:

```text
Use $gem-bump to bump rails and create a commit.
Use $gem-bump to bump rails, sidekiq, and pg without committing.
```

For each gem, the skill:

1. Resolves the candidate with Bundler metadata.
2. Requires a seven-day cool-off period and a matching upstream release tag.
3. Runs a conservative update only after both gates pass.
4. Reports primary and transitive changes, release notes, and advisories.
5. Runs the project's tests.
6. Creates a changelog-rich commit only when explicitly requested.

For primary and transitive gems, the skill checks RubyGems changelog links,
published documentation, and tagged source files alongside upstream releases.
It follows version indexes such as [HTTPX release notes](https://honeyryderchuck.gitlab.io/httpx/#release-notes)
and cites the verified page for each version.

Gate overrides must name the gem and be given in the same request, for example:

```text
Use $gem-bump to bump foo and create a commit. Skip the cool-off for foo.
```

## Requirements

- A Bundler-managed Ruby project with a tracked `Gemfile.lock`
- Network access to RubyGems and the upstream source host
- A project test command
