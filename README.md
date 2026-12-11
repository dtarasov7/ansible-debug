# inspect_step

[English](README.md) | [Русский](README-ru.md)

`inspect_step` is an interactive strategy plugin for debugging Ansible playbooks and roles before each task is executed. It extends Ansible's `linear` strategy.

Current version: **2.8.0**.

Choose the implementation for your installed **ansible-core** version:

| ansible-core | Standalone file / strategy name |
| --- | --- |
| 2.11 (Python 3.7 on the control node) | `inspect_step_2_11.py` / `inspect_step_2_11` |
| 2.12–2.13 | `inspect_step.py` / `inspect_step` (unchanged) |
| 2.14–2.18 | `inspect_step_2_14.py` / `inspect_step_2_14` |
| 2.19–2.20 | `inspect_step_2_19.py` / `inspect_step_2_19` |
| 2.21 | `inspect_step_2_21.py` / `inspect_step_2_21` |

## Main features

- display the current task source before deciding whether to run it;
- run, skip, or continue without further normal task stops;
- explicitly run one selected task with task-level `no_log` disabled;
- run a dynamic `include_tasks` or `include_role` completely, then resume task stops;
- control explicit meta actions without exposing Ansible's implicit lifecycle tasks;
- browse a flat or include-aware task tree and select an exact task breakpoint by ID;
- run to task-name, role, or tag breakpoints with `go`;
- inspect variables, nested paths, patterns, host-specific values, and task arguments;
- evaluate `when` conditions before execution and compare Jinja results across task hosts;
- explicitly evaluate a trusted lookup expression once for one selected host;
- preview host-specific loop items and `loop_control` metadata without executing the task;
- evaluate an expression, `when`, templated arguments, or a template for one selected loop item;
- inspect the previous task result with optional depth limiting;
- automatically display watched Jinja expressions at each stop;
- preview an `ansible.builtin.template` result on screen or save it locally before execution;
- limit the display depth of large mappings and sequences;
- temporarily change a variable for all play hosts or one selected host;
- explicitly ignore an unhandled task failure and continue the playbook;
- mask common secret keys in safe inspection commands;
- persistent command history, filtering and `!NUMBER` replay, with arrow-key navigation through Python `readline` when available.

## Requirements

- `ansible-core >= 2.11.0, < 2.22`;
- a Python version supported by the installed Ansible release;
- interactive standard input for command-line editing.

Each new variant strictly checks its own version range at startup. The original `inspect_step.py` remains for 2.12–2.13. Plugin compatibility does not imply that an Ansible release is still maintained.

## Quick start

Copy the matching standalone file from `strategy_plugins/` into your Ansible project and configure the plugin path:

Use the filename without `.py` as the strategy name. For ansible-core 2.11, set `strategy: inspect_step_2_11`. On Python 3.7, ansible-core 2.11 itself warns that 2.12 requires Python 3.8. [Ansible-core 2.11 porting guide](https://docs.ansible.com/projects/ansible-core/2.13/porting_guides/porting_guide_core_2.11.html)

The `inspect_step` example below applies to 2.12–2.13.

```ini
[defaults]
strategy_plugins = ./strategy_plugins
```

Select the strategy in a play:

```yaml
---
- name: Debug application role
  hosts: web
  strategy: inspect_step

  roles:
    - application
```

Run the playbook with `--step`:

```bash
ansible-playbook -i inventory playbook.yml --limit web01 --step
```

At startup, the plugin prints `inspect_step version 2.8.0` and the Ansible compatibility status. Before each executable task it displays the task definition and opens the `inspect-step>` prompt.

When a task or loop item is skipped, the inspector immediately prints a cyan `skipping: [HOST]` line with the task name and available reason (`skip_reason`, `false_condition`, `msg`). Older Ansible versions show the task's `when` list when `false_condition` is unavailable. This works without `-v`, including with `display_skipped_hosts=false`; `no_log` results remain censored.

Tasks excluded by tags are hidden by default. Enable their display at startup:

```bash
ANSIBLE_INSPECT_SHOW_TAG_SKIPS=true ansible-playbook -i inventory playbook.yml --step --tags application
```

At the prompt, use `tag-skips on`, `tag-skips off`, or `tag-skips` to check the setting. Each `skipping: [tags]` entry includes task tags, `--tags`, `--skip-tags`, and the source path. Exclusions appear at their position between executed tasks, including dynamic include children. Toggling affects future exclusions only; past entries are not replayed. These entries describe filtering: excluded tasks never prompt or increase the recap's `skipped` count. See the [user guide](UserGuide.md) for details.

## Essential commands

```text
r | run                         run the current task
r! | run!                       run with task-level no_log disabled
ra | run-all                    run a dynamic include completely, then resume stops
s | skip                        skip the current task
c | continue                    run and disable normal task stops
g | go                          run until a configured breakpoint
w                               display the current task again
history [TEXT|regex=PATTERN]    show numbered history with an optional filter
!NUMBER                       replay a command by number
hosts                           list play hosts after --limit
vars|v|var [SELECTOR] [host=HOST] [depth=N]
                                inspect variables with masked secrets
vars!|v!|var! [SELECTOR] [host=HOST] [depth=N]
                                inspect variables without masking
set NAME VALUE [host=HOST]      temporarily change a variable
e | eval JINJA [host=HOST]      evaluate a composite Jinja string
eval-lookup JINJA [host=HOST]   evaluate once with lookups enabled
eval-all JINJA [diff=true]      evaluate for every current task host
when [HOST|all]                 preview current when conditions
loop [HOST|all] [depth=N]       preview loop items with masking
loop eval ITEM JINJA [host=HOST]
loop when|args|template ITEM [host=HOST]
                                inspect one loop item without executing it
result [HOST|all] [depth=N]     inspect the previous result
tag-skips [on|off]              show/hide tasks excluded by tags
watch add JINJA [host=HOST]     add an expression watch
tasks [tree] [FILTERS]          browse tasks and include hierarchy
break pick TASK_ID              add an exact breakpoint from the task browser
break task REGEX                add a task-name breakpoint
break when CONDITION [host=HOST]  stop go when a condition is true
break changed EXPR [host=HOST]    stop go when an expression changes
a | args                        display templated task arguments
raw                             display original task arguments
template [HOST]                 preview a rendered template
template-save FILE [HOST]       save a rendered template locally
h | help | ?                    display command help
```

`vars` is the primary command, with `v` and `var` as short aliases. `SELECTOR` may be an exact name, dotted path, Jinja expression, `glob=PATTERN`, or `regex=REGEXP`. A glob is a wildcard pattern for top-level variable names: `*` matches any number of characters (`v glob=role_*`), `?` matches one (`v glob=role_?`), and `[ab]` matches one listed character (`v glob=role_[ab]`). The `glob=` prefix is required; unprefixed brackets are Jinja indexing, as in `v groups[tg][0]`. Optional `host=HOST` and `depth=N` parameters work with all three names. The `!` suffix disables masking. A computed expression can reveal a secret.

`tasks` lists the statically known play tasks with IDs stable within the current play; `tasks tree` also shows role and include nesting. Filters are `host=HOST`, `regex=REGEXP`, `role=NAME`, and `tag=TAG`. Dynamic `include_tasks` and `include_role` children appear after Ansible expands them at runtime. Use `break pick TASK_ID` to create an exact UUID-based breakpoint for a listed executable task.

`r!` and `run!` execute only the selected task with its task-level `no_log` disabled. The inspector prints a warning because results, arguments, diffs, and secrets can reach stdout and callback logs. Module arguments independently marked `no_log` by a module may remain sanitized.

After an unhandled task failure, `inspect-failure>` offers `i | ignore` to continue with the current step setting, `c | continue` to continue without normal task stops, or `a | abort` to preserve standard Ansible failure behavior.

To evaluate a Jinja variable, use `eval {{ variable_name }}` or `v {{ variable_name }}`. The command `v variable_name` shows its source value. In a full `vars` listing, failures reading individual keys, including lazy evaluation inside `hostvars`, appear as `<ERROR: ...>` while the remaining keys are displayed. Repeated calls display the values and errors again.

Use `vy` / `varsy` and `ey` / `evaly` for YAML output:

```text
vy config
varsy glob=app_* host=web01 depth=2
vy {{ config }}
vy! config
ey {{ config }}
evaly {{ config }} host=web01
```

`vy` and `varsy` accept the same selectors, `host=HOST` and `depth=N` as `vars`. Append `!` to disable secret masking. `ey` and `evaly` evaluate expressions with lookups disabled and display YAML without masking, following `eval` behavior.



Long terminal output from `vars` / `v` / `var`, `varsy` / `vy` and `eval` / `e` / `evaly` / `ey` is paginated according to terminal height. At `-- More --`, press an action key. Actions take effect immediately without Enter, in either case and with the Russian keyboard layout:

- Enter, Space, `n` / `N` or `т` / `Т` displays the next screen.
- `q` / `Q` or `й` / `Й` stops the listing and returns to `inspect-step>`.
- `a` / `A` or `ф` / `Ф` displays all remaining output without pauses.

Short output appears immediately. Redirected output is displayed without interactive pauses.

## Check mode

Use Ansible check and diff modes together with the inspector when you want modules to predict changes before a normal run:

```bash
ansible-playbook -i inventory playbook.yml --limit web01 --check --diff --step
```

The prompts and commands remain available. `r`, `r!`, `c`, and `g` queue tasks with `ansible_check_mode=True`; `s` does not invoke the task at all. A `changed` result means “would change” only when the module implements check mode correctly. Unsupported modules may be skipped or return incomplete registered data. Check mode is not a security boundary: `check_mode: false`, controller-side lookups including `eval-lookup`, `template-save`, custom plugins, caches, and logging can still have real effects. See the detailed user guide before relying on `--check`.

## Documentation

- [Detailed user guide](UserGuide.md)
- [Русское руководство пользователя](UserGuide-ru.md)
- [Architecture diagrams](diagramms/)
- [Russian technical overview presentation](presentation/inspect-step-technical-overview-ru.md) ([PowerPoint](presentation/inspect-step-technical-overview-ru.pptx))
- [Changelog](CHANGELOG.md)
- [Русская история изменений](CHANGELOG-ru.md)
- [Runnable two-host example](example/)


### Expression breakpoints

```text
break when my_var is defined
break when my_var is defined and my_var == 'ready'
break when retries | int > 3 host=web01
break changed my_var
break changed app_config.workers
break changed servers | length
break changed my_var is defined
break list
go
```

`break when` stops `go` when its condition is true. Use a bare Jinja expression, following Ansible `when` syntax without `{{ }}`. Comparisons, filters, `and`, `or`, `not` and nested values are supported. A condition that remains true can stop the next `go` again before the following task.

`break changed` compares an expression's result with its previous successful observation independently for each host. Adding the breakpoint seeds snapshots for the current task's active hosts. A host encountered later receives its baseline on its first observation. Nested mappings and sequences are stored as detached snapshots. Each change updates the snapshot so subsequent `go` commands wait for another change.

Transitions between undefined and defined values, including `null`, count as changes. `break changed my_var is defined` observes both directions of the existence transition. `break when my_var is defined` checks current existence.

Checks run before each task visited by `go`. Without `host=`, all active hosts for that task are checked. With `host=HOST`, the selected host is checked when active for the task. Matches are combined with other breakpoints using OR. Each hit reports its ID, host and reason.

Changes made by `set_fact` or `register` are detected before the next checked task, using that task's task/role variable context. Intermediate changes within a running task or loop are outside these observations. `continue` and `run-all` retain their stop-suppression behavior.

Lookups are disabled, including nested access through `hostvars`. Evaluation errors are reported as `BREAKPOINT #ID [HOST] ERROR` and stop `go` for inspection before task execution. An error preserves the last successful snapshot. Manage these breakpoints with `break list` and `break delete ID`.


## Command history

History is loaded from `~/.ansible/debug-history`, extended in memory and saved on exit. Override the path with `ANSIBLE_INSPECT_HISTORY_FILE`. By default, the most recent **500 commands** are loaded and saved. Set `ANSIBLE_INSPECT_HISTORY_LIMIT` to a positive integer to change the limit, for example `ANSIBLE_INSPECT_HISTORY_LIMIT=1000`.

```text
history
history vars
history regex=^(vars|vy|eval)
!42
```

Filtering preserves the original numbers. `!42` immediately executes command 42. Both `inspect-step>` and `inspect-failure>` share the history. The file has mode `0600` and stores full commands, including `set` arguments. See section 14 of the user guide for details.

## Security notice

Secret masking is heuristic. `r!`, `run!`, `eval`, `eval-lookup`, `eval-all`, watches, `raw`, `vars!`, `v!`, `var!`, `loop!`, `result!`, `args!`, and template preview commands can expose sensitive data, and values entered with `set` remain in persistent command history. `vars`, `v`, and `var` mask secrets by default. Ansible lookup plugins are disabled for `vars`/`v`/`var` expressions, `eval`, `eval-all`, `loop eval`, and watches. `eval-lookup` deliberately enables them for one selected host and prints a warning before every evaluation; a lookup runs on the controller and may read files, invoke commands, access external systems, or cause side effects. Evaluating `when`, templating task arguments, or previewing a loop, selected loop item, or template follows normal Ansible templating and can also execute lookups present in the task. Ignoring a task failure changes its recap status but does not undo remote-side changes made before the failure. Review the security section of the user guide before using the inspector with production systems or secrets.

## License

[MIT](LICENSE)

[Compatibility checks and test instructions](tests/README.md).

### Saved breakpoints and watches

Rules are saved automatically under `~/.ansible/inspect-step/state/`. Profiles use the playbook directory, input playbooks and inventory sources. Set `ANSIBLE_INSPECT_STATE_DIR` to change the storage directory.

On the next `--step` run, the first prompt shows the file, timestamp and rule counts. Enter `r` to restore, `l` to inspect the saved definitions, or Enter to start a clean session. Startup choices support uppercase and the Russian keyboard layout: `r`/`R`/`к`/`К` restores rules, `l`/`L`/`д`/`Д` lists them. Restored rules are listed. Rule changes are saved automatically in both restored and clean sessions. Starting a clean session preserves the previous file until the first rule change. Adding, deleting or clearing rules replaces the saved set with the current session rules.

- `state list` shows the file, autosave status and current rules.
- `state save` saves the current rules and enables autosave.
- `break clear` clears current breakpoints.
- `watch clear` clears current watches.
- `state clear` clears both lists, including the saved rules when autosave is enabled.
- `state forget` removes the profile file and disables autosave. Current rules remain active.

`ANSIBLE_INSPECT_STATE_MODE` accepts `ask` (default), `restore` or `clean`. The latter choices skip the question.

Definitions are persisted. Watch values are evaluated again and `break changed` gets a fresh baseline on restoration. `break pick` uses source path with line number, task name and action. Source edits may require selecting the task again. Restored task selections are listed as pending source matches. Breakpoints are checked during `go`.

Files use mode `0600` and contain expressions in plain text. Writes are atomic. Concurrent changes to the file disable autosave with a warning. Explicit `state save` replaces the saved set.


The `result` and `result!` commands support paging with the same `n`/`q`/`a` keys as variable display.

Newly entered `g`, `c`, `r`, `r!`, `ra`, `s`, `w`, and bare `v`/`vars` commands are excluded from in-memory, readline and file history. `v` and `vars` with arguments are recorded.
