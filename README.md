# Repon

Repon is short for 'Repo-N', where N stands in for many. It is a terminal UI for seeing and acting across many git repositories at once.

Run `repon` in a directory and it lists every git repository it finds underneath, with each one's branch, how far it is ahead or behind, and whether it has uncommitted changes. You can filter and sort the list, select several repositories, and run a command across all of them in one go.

Staging, committing, diffing and rebasing inside one repository stay with [lazygit](https://github.com/jesseduffield/lazygit) or your editor. Repon opens them in the repository under the cursor and comes back to the list afterwards, so it works alongside lazygit rather than replacing it.

## Status

Alpha, and published to every channel below. The keybindings, `config.toml` and the Filter language have settled enough to be worth learning.

## Installing

Repon runs on macOS and Linux. It is not portable to Windows and will not be: an Action puts each step in a new session with `setsid(2)` and reads it back over a PTY, and Windows has neither.

Homebrew is the shortest route and needs no Rust toolchain:

```sh
brew install paulchiu/tap/repon
```

crates.io carries the same release:

```sh
cargo install repon --locked
```

To build the unreleased tip instead:

```sh
cargo install --git https://github.com/paulchiu/repon --locked repon
```

That needs a Rust toolchain and takes about a minute. If your git configuration rewrites GitHub HTTPS URLs to SSH, cargo's own git client cannot authenticate against it; prefix the command with `CARGO_NET_GIT_FETCH_WITH_CLI=true` to fetch through the git CLI instead.

Every channel is fed by one tag. [docs/spec/releasing.md](docs/spec/releasing.md) describes each channel and what feeds it.

## Using it

`repon` opens the interface on the current directory. With no configuration, that directory is the only place it looks. Press `?` for the list of keys.

- `/` filters the list as you type. A plain word matches repository names, and terms can be combined and negated. A repository whose state hasn't been read yet matches neither a term nor its negation, so filtering for unmerged branches won't include repositories Repon hasn't checked.
- `Space` selects a row, `v` starts a range and `a` selects everything listed. `o` opens the sort menu.
- `!` opens the Launcher palette, which hands off to lazygit, an editor or a shell in the repository under the cursor. The terminal is restored when you come back.
- `;` opens the Action palette, which runs a configured command, or one you type, across the Selection. Each step runs in its own session, optionally through an interactive shell so aliases and functions from your rc file work, and the detail pane shows each step's output as it runs.
- `m` opens the management operations: `ignore` hides a repository (and shows it again), keeping the `[[repo]]` entries Repon owns; `sync` fast-forwards the Selection to its tracked upstream; `delete` removes working trees permanently. Each one asks for confirmation first.

Repository state is refreshed in the background, and a refresh can be cancelled. Linked worktrees appear under the repository they belong to, and submodules stay hidden until you ask for them. A value that isn't known yet is left blank rather than shown as zero.

## Configuration

Configuration lives in `~/.config/repon/config.toml`. It is optional, and adds named Sets (which directories to look in and what to leave out), Launchers and Actions.

```sh
repon config            # print the resolved config paths
repon config --example  # print an annotated example config
repon sets              # list declared Sets with their roots and match counts
repon status            # print the table as JSON without opening the interface
```

If `config.toml` turns them on, Repon fetches periodically and can fast-forward repositories that are behind, as long as the fast-forward is clean.

Themes adjust the terminal's own palette, and Repon falls back to a checked ASCII glyph set when the font can't draw the full one.

[docs/spec/config.md](docs/spec/config.md) covers every config key, and [docs/spec/keybindings.md](docs/spec/keybindings.md) the full key map.

## Building

Needs a Rust toolchain that supports edition 2024, and [just](https://github.com/casey/just) for the task recipes.

```sh
cargo run -p repon
just ci        # what the GitHub workflow runs: format, lint, test, docs, isolation, build
```

The workspace is two crates. `crates/repon-core` computes state and knows nothing about rendering; `crates/repon` is the terminal interface and, for now, its only consumer. Splitting them this way keeps a second consumer from becoming a second interface stack.

## Design principles

Every displayed value knows whether it is unknown, loading, fresh, stale, or failed, and rendering is a total function of that state. The screen never contradicts itself, and an absent value never renders as zero.

Anything automatic performs the narrowest operation that cannot lose work, or none at all. Anything ineligible is reported rather than fixed.

Repon is useful pointed at a directory with no configuration at all. Configuration layers named Sets, Launchers and Actions on top of that; it never gates basic use.

One keystroke reaches lazygit, an editor, or a shell in the Repo under the cursor, and the terminal comes back exactly as it was found.

## Influences

The problem statement comes from [mrx](https://github.com/benfriebe/mrx), a multi-repo tool covering similar ground. It established that the outer loop is worth a tool of its own, and it is where Repon's design principles came from: per-cell provenance, and the feedback rules.

The visual language comes from [superfile](https://github.com/yorukot/superfile): bordered panels, restrained colour, calm spacing, and the philosophy of picking a narrow lane and polishing it.

The interaction structure comes from [lazygit](https://github.com/jesseduffield/lazygit): context-sensitive keybindings, an always-visible footer, and a Selection that drives a detail pane.

superfile and lazygit are both MIT licensed.

## Documents

- [llms.txt](llms.txt): agent-friendly project index and configuration quickstart.
- [AGENTS.md](AGENTS.md): how work moves through this repo, for agents and for people.
- [GLOSSARY.md](GLOSSARY.md): the project glossary. Terms like Repo, Worktree, Set, Filter, Selection, Launcher and Action are used in their defined senses throughout this repo.
- [docs/product.md](docs/product.md): what Repon is for and what it refuses to do.
- [docs/adr/](docs/adr/): architecture decision records.
- [docs/spec/](docs/spec/): the specifications those decisions point at.
- [docs/research/](docs/research/): the research the decisions rest on.

## Licence

MIT. See [LICENSE](LICENSE).
