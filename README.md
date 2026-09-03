# 84codes Codex plugins

A Codex plugin marketplace maintained by
[84codes](https://github.com/84codes).

## Install the marketplace

```sh
codex plugin marketplace add 84codes/codex-plugins
```

Then install a plugin:

```sh
codex plugin add gem@84codes
```

Start a new Codex session after installation so its bundled skills and tools
are available.

## Plugins

| Plugin | Description |
| --- | --- |
| [gem](plugins/gem) | Safely update Ruby gems with provenance gates, release notes, advisory checks, tests, and optional commits. |

## Develop locally

Register this checkout and install the plugin from it:

```sh
codex plugin marketplace add /path/to/codex-plugins
codex plugin add gem@84codes
```

After changing a plugin, update its manifest version, reinstall it, and start a
new Codex session to pick up the updated skills.

## License

MIT
