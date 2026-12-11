# Changelog

All notable changes to this project are documented in this file.


## [2.8.0] - 2026-12-11

- Added paging to `result` and `result!`. Excluded `g`, `c`, `r`, `r!`, `ra`, `s`, `w`, and bare `v`/`vars` from command history.

## [2.7.0] - 2026-12-10

- Added saved breakpoints and watches with a startup restore prompt, clean sessions and state/clear commands.
- Startup restore/list choices accept uppercase letters and the Russian keyboard equivalents (`к`/`К`, `д`/`Д`).
- Enabled automatic saving of rule changes in clean sessions. Enter at startup preserves the previous file until rules are changed, then saves the current set, including newly added breakpoints.
- Highlighted rejected inspector commands using the Ansible error color. Startup `l` displays saved breakpoints and watches in their usual list format.
- Require `watch add EXPRESSION` when adding watches. Invalid watch subcommands display a highlighted usage message.

## [2.6.0] - 2026-12-10

### Added

- Command history retains the most recent 500 entries by default, configurable through `ANSIBLE_INSPECT_HISTORY_LIMIT`. Atomic saves merge concurrent sessions and trim older entries.
- Persistent `~/.ansible/debug-history` with startup loading, exit saving, `history` filters, `!NUMBER` replay and an `ANSIBLE_INSPECT_HISTORY_FILE` path override. Concurrent sessions append under a file lock, and the file has mode `0600`.
- `break when` conditional breakpoints and `break changed` expression tracking with host selection, independent snapshots, undefined transitions and `go` stops on evaluation errors.

## [2.5.0] - 2026-12-09

### Added

- Terminal paging for variables and `eval` results, with next-page, stop and show-all actions.
- YAML variable output through `vy` / `varsy` (including `!` variants) and expression output through `ey` / `evaly`.

### Fixed

- Pager hotkeys act immediately without Enter, including uppercase and Russian keyboard equivalents (`т`, `й`, `ф`).
- A failure evaluating an individual key in a lazy mapping (such as a Vault lookup inside `hostvars`) is displayed alongside that key, preserving other variables and repeated `vars` calls.

## [2.4.0] - 2026-12-09

### Added

- Standalone `inspect_step_2_11` strategy for ansible-core 2.11 and Python 3.7 on the control node.

## [2.3.0] - 2026-10-16

### Changed

- Tag exclusions appear at their position between executed tasks, including dynamic includes and trailing play exclusions. `tag-skips on` enables future output without replaying history. Unvisited `rescue` branches, `--start-at-task`, `end_play`, and unhandled failures are respected.

## [2.2.0] - 2026-10-16

### Added

- Explicit cyan `skipping` output with task and loop-item reasons in step mode, including manual skips and older Ansible versions without `false_condition`, preserving `no_log` result censorship.
- Optional `--tags` / `--skip-tags` exclusion diagnostics: `ANSIBLE_INSPECT_SHOW_TAG_SKIPS=true` at startup and `tag-skips [on|off]` at the prompt, including dynamic tasks and roles.
- Integration coverage for skip reasons, runtime toggling, color, and unchanged execution/recap compared with `linear`.

## [2.1.0] - 2026-09-28

### Added

- Standalone strategy variants for ansible-core 2.14–2.18, 2.19–2.20 and 2.21, with strict version gates, adapted handler/result APIs, modern template trust and lookup blocking.
- Interactive two-host compatibility checks and a reproducible variant generator; the original 2.12–2.13 file is unchanged.

## [2.0.0] - 2026-09-25

### Changed

- Variable-name glob searches now require `glob=PATTERN`; `regex=REGEXP` remains explicit. Unprefixed brackets are always Jinja indexing, and unprefixed operators are evaluated as expressions. Migrate `v role_*` to `v glob=role_*`.
- Expanded English and Russian documentation with glob syntax, examples, and the migration rule.

## [1.3.1] - 2026-09-25

### Fixed

- Interpret bracket indexing such as `groups[tg]` and `groups[tg][0]` as Jinja expressions when the root is a variable container, while retaining glob character classes such as `role_[ab]`.

## [1.3.0] - 2026-09-25

### Added

- Added `var`/`var!` aliases and Jinja expressions with filters and multiple variables to `vars`, `v`, and `var`; expression evaluation uses the selected host's variables with lookups disabled.
- Updated command documentation and variable-flow diagrams.

## [1.2.0] - 2026-08-25

### Added

- Added `r!`/`run!` to execute one selected task with task-level `no_log` disabled, with an explicit secret-exposure warning and no mutation of the original task.

## [1.1.0] - 2026-08-24

### Added

- Added `ra`/`run-all` to execute a dynamic `include_tasks` or `include_role` tree completely and resume normal task stops afterward.
- Added `a` as a short alias for the masked `args` command at the ordinary task prompt.
- Added flat and tree task browsing with host, regular-expression, role, and tag filters; runtime-expanded dynamic include children are appended to the catalog.
- Added `break pick TASK_ID` for exact UUID-based breakpoints selected from the task browser.

### Fixed

- Every explicit meta task now opens one inspector prompt for its active lockstep host group and can be skipped without affecting Ansible's implicit lifecycle tasks.

## [1.0.0] - 2026-08-21

### Added

- Interactive `inspect_step` strategy based on the Ansible 2.13 `linear` strategy and native `--step` flow.
- Task execution controls: `r`/`run`, `s`/`skip`, and `c`/`continue` without further stops.
- Post-failure prompt for explicitly ignoring an unhandled task failure and continuing the play for affected hosts.
- Automatic masked task source preview and the `w` command for repeating it.
- Unified safe `vars` command with the complete `v` short alias: exact names, nested mapping/JSON/sequence paths, globs, explicit `regex=REGEXP`, `host=HOST`, `depth=N`, and explicitly unmasked `vars!`/`v!` forms.
- Host-aware inspection and a command that lists play hosts after inventory and `--limit` processing.
- Original and templated task argument inspection with safe and explicitly unmasked modes.
- Composite Jinja expression evaluation for the default or an explicitly selected host, with structured output and Ansible lookups disabled.
- Explicit one-host `eval-lookup` evaluation with Ansible lookups enabled, a warning before every call, structured unmasked output, and no watch or cross-host mode.
- Cross-host Jinja evaluation with optional difference collapsing through `eval-all`.
- Pre-execution evaluation of `when` conditions for one host or all current task hosts.
- Host-aware preview of modern `loop` and legacy `with_*` items, including `loop_control` metadata, depth limiting, and masked or explicitly unmasked output.
- One-item loop context for evaluating a Jinja expression, `when`, templated task arguments, or a template without executing the item.
- Host-aware, depth-limited inspection of the previous task result with masked and explicitly unmasked modes.
- Process-local expression watches automatically displayed at interactive stops.
- Task-name regular-expression, exact role, and exact tag breakpoints with `go` execution.
- Host-specific preview of `ansible.builtin.template` results on screen or in a protected local file.
- Recursive heuristic masking for common secret key names.
- Runtime top-level variable changes for all play hosts or one selected host.
- Readline command history and cursor-based line editing when available.
- Runnable two-host example for facts, role variables, `set_fact`, `register`, templates, handlers, different loop items per host, `loop_control`, conditions, and a tagged breakpoint target.
- English and Russian README files, detailed user guides, changelogs, and PlantUML architecture diagrams.
- Complete English and Russian documentation of `--check` behavior, predicted results, unsupported modules, controller-side effects, and inspector command semantics.
- Startup version output: `inspect_step version 1.0.0`.
- Startup compatibility check with a supported-range status, a partial-compatibility warning for versions older than 2.12, and a clear incompatibility error for 2.14 and newer.

### Fixed

- Single or double quotes around breakpoint values are now treated as grouping syntax instead of literal pattern characters.
