The sidebar that lists sessions, machines, panes, files, agents and git state.

The session rail is a sidebar down one edge of the screen. It lists your sessions, the panes in the current session, the files in the focused pane's directory, the agents at work, and the git state of the focused pane. Everything on it can be reached with the mouse or the keyboard.

**Try it live:** the [Workspaces track](https://tuios.dev/learn?t=workspaces) opens the rail and walks it in your browser.

## Showing and hiding it

The rail is on by default, on the right edge, 24 columns wide.

| How | What it does |
|-----|--------------|
| <kbd>Ctrl</kbd>+<kbd>B</kbd> <kbd>b</kbd> | Show or hide the rail |
| Palette: `Toggle sidebar` | The same |
| <kbd>Ctrl</kbd>+<kbd>B</kbd> <kbd>H</kbd> *(Added in v0.9.3)* | Show or hide the second rail, on the other edge. See [Both edges](#both-edges) |
| `appearance.sidebar.enabled` | Whether a new session shows it. Default `true` |

```bash
tuios set-config appearance.sidebar.enabled false
tuios set-config appearance.sidebar.position left
```

In a daemon session, the rail belongs to the session. When you show or hide it on one client, every client of the session shows or hides it, and the panes take the new space on every client. A new session takes the setting of the first client that attaches. When you toggle the rail, TUIOS also keeps the new value in your config for the next new session. A reload of the config file does not change the rail of a running session. The width of the rail stays per client. See [The rail with more than one client](Sessions-and-Daemon-Mode#the-rail-with-more-than-one-client).

`position` is `right` (default), `left` or `hidden`. `width` is the preferred width in columns on a wide screen (default `24`). A config file that sets `enabled`, `position` or `width` keeps its value, so an install from before v0.8.0 whose file names them keeps the old rail. On a narrow screen, or after <kbd>&lt;</kbd>, the rail collapses to a one-column strip of marks. Hover the strip for a label (`tooltips`).

## Both edges

*(Added in v0.9.3)*

You can show a rail on each edge of the screen. Each rail has its own width, sections and custom command. Turn on the second edge in `config.toml`:

```toml
[appearance.sidebar]
position = "right"
sections = "sessions,terminals,agents"

[appearance.sidebar.left]
enabled = true
width = 28
sections = "files,git"
```

| How | What it does |
|-----|--------------|
| <kbd>Ctrl</kbd>+<kbd>B</kbd> <kbd>b</kbd> | Show or hide the original rail |
| <kbd>Ctrl</kbd>+<kbd>B</kbd> <kbd>H</kbd> | Show or hide the second rail. It does not turn on an edge that has no `enabled = true` |
| <kbd>e</kbd>, while a rail has the keyboard | Move the keyboard to the rail on the other edge, and back |
| Drag the inner border | Change the width of that rail, for this client only |

Both rails read the same sessions, files and git state. Each rail has its own scroll, cursor and mouse areas. On a narrow screen the second rail closes first. Every key of the edge tables is on the [configuration page](Configuration#two-edges).

### A daemon session in a rail

*(Added in v0.10.0)*

A rail can show the panes of a daemon session in place of its sections. Set `session` in the edge table:

```toml
[appearance.sidebar.left]
enabled = true
width = 36
session = "side-left"
```

The panes of that session stack top to bottom in the rail. Click a pane to type in it. With the rail focused, <kbd>Ctrl</kbd>+<kbd>B</kbd> <kbd>-</kbd> makes a new pane below the others. `session_workspace` shows the rail only on one workspace. A detach does not stop the programs. See [A daemon session in a rail](Configuration#a-daemon-session-in-a-rail).

## The sections

| Section | What it lists |
|---------|---------------|
| `sessions` | Every session, grouped by machine when you have [remote hosts](Remote-Hosts). Worktree sessions sit under their repository, labelled by branch. A `global` group appears once a second machine is reachable. Sessions in a [space](Sessions-and-Daemon-Mode#spaces) sit under one heading for each space, in the order `tuios ls` uses *(Added in v0.10.1)* |
| `terminals` | The panes of the current session |
| `files` | The focused pane's directory. The list updates when a file is added, removed or renamed. See [the files section](Configuration#the-files-section) |
| `agents` | Every pane running a coding agent, with its state. See [Agents](Agents) |
| `git` | The focused pane's repository, branch, and how far it is ahead of or behind its upstream |
| `custom` | The output of a command you write, one row per line. See [The custom section](Configuration#the-custom-section) |

`appearance.sidebar.sections` is one string that says which sections the rail draws, in what order, and the most each may take:

```toml
[appearance.sidebar]
sections = "sessions:25,terminals,files:25,agents:34"
```

A name left out is a section the rail does not draw. The percent is a ceiling, not a reservation. `spacer` is an empty block you can repeat to add a gap or push the next section to the bottom. The `git` and `custom` sections are not in the default layout, so add them by name:

```toml
[appearance.sidebar]
sections = "sessions:25,terminals,git,files:25,agents:34"
```

The settings page (<kbd>,</kbd> in window mode) has an editor for this under Sidebar, Sections. The full syntax is on the [configuration page](Configuration#sections).

The last section in the layout is pinned to the bottom of the rail. A divider row sits above it. Drag the divider, or put the cursor on it and press <kbd>&lt;</kbd> or <kbd>&gt;</kbd>, to move the split. A double click on it, or <kbd>Enter</kbd>, restores the layout's own share.

`appearance.git_dirty` (default `true`) adds counts of staged, changed and untracked paths to the git section. It is the only part of the section that walks the working tree, so turn it off on a very large repository.

### A section with more rows than it can show

*(Added in v0.9.3)*

A section shows as many rows as fit. Its last line is `… +N` for the rows that do not show. The mouse wheel over a section scrolls it. The keyboard cursor scrolls the section to stay in view.

While rows are out of view, the section draws a scroll thumb on the rail's edge rule, next to its rows. The thumb uses a cell of the rule, so the rows keep their full width.

- The size of the thumb shows the part of the rows that is on the screen.
- The thumb is at the first line only at the top of the section, and at the last line only at the bottom.
- A hover preview of the panes of another session gets a thumb too.
- The collapsed strip and a section of one line have no thumb.

The thumb uses the `scrollbar_thumb` glyph of the [glyph set](Configuration#glyph-sets): `┃` by default, `#` with `--ascii-only` and `█` in the `heavy` set. When the thumb and the rule have the same glyph, as with a heavy border, the thumb is `█` (`#` with `--ascii-only`). `appearance.scrollbar` and `appearance.hide_scrollbar` change only the scroll bar of a pane.

## Using it with the keyboard

Move the keyboard into the rail with <kbd>s</kbd> in window management mode, or <kbd>Ctrl</kbd>+<kbd>B</kbd> <kbd>e</kbd> from anywhere. The same keys take you back to the panes. <kbd>Esc</kbd> also leaves.

While the rail has the keyboard, these keys from `[keybindings.sidebar]` apply:

| Key | Action |
|-----|--------|
| <kbd>j</kbd> / <kbd>k</kbd>, <kbd>Down</kbd> / <kbd>Up</kbd> | Move the cursor |
| <kbd>g</kbd> / <kbd>G</kbd>, <kbd>Home</kbd> / <kbd>End</kbd> | First or last row |
| <kbd>l</kbd> / <kbd>h</kbd>, <kbd>Right</kbd> / <kbd>Left</kbd> | Next or previous section |
| <kbd>Tab</kbd> / <kbd>Shift</kbd>+<kbd>Tab</kbd> | Cycle sections |
| <kbd>Enter</kbd> | Activate the row: attach the session, or focus the pane |
| <kbd>1</kbd>-<kbd>9</kbd> | Jump to a session by its position |
| <kbd>J</kbd> / <kbd>K</kbd> | Move a session or machine down or up the rail |
| <kbd>n</kbd> | New session. Asks which machine when there is more than one |
| <kbd>t</kbd> | New terminal in the session |
| <kbd>r</kbd> | Rename the pane under the cursor |
| <kbd>c</kbd> | Recolour the pane under the cursor |
| <kbd>m</kbd> | Open the menu for the row under the cursor |
| <kbd>x</kbd> | Open that menu on its Close or Kill entry |
| <kbd>f</kbd> | Agents: show all sessions, or only this one |
| <kbd>o</kbd> | Agents: sort by what needs you (`you`, the default), by priority (`pri`), or by most recent (`rec`) |
| <kbd>i</kbd> | Open the mailbox for the pane under the cursor |
| <kbd>/</kbd> | Search every pane in every session. `@state` filters by agent state |
| <kbd>&lt;</kbd> / <kbd>&gt;</kbd> | Collapse or expand the rail. On the divider, move the split |
| <kbd>?</kbd> | Show the rail's keys |

On a row of the files section, `[keybindings.sidebar_files]` answers first: <kbd>a</kbd> create, <kbd>r</kbd> rename, <kbd>d</kbd> delete to the trash, <kbd>D</kbd> delete permanently, <kbd>y</kbd> copy, <kbd>x</kbd> cut, <kbd>p</kbd> paste, <kbd>Y</kbd> copy the absolute path.

On an agent row, `[keybindings.sidebar_agents]` answers first:

| Key | Action |
|-----|--------|
| <kbd>r</kbd> | Reply to the agent. The line opens under the Inbox, and the message is typed when the agent is at rest |
| <kbd>v</kbd> | [Review](Inbox-and-Review#reviewing-an-agents-changes) the pane's changes |
| <kbd>u</kbd> | Mark the pane's finished turn unread again, for every client |
| <kbd>z</kbd> | Snooze the pane's Inbox item |
| <kbd>x</kbd> | Drop the newest queued message. <kbd>u</kbd> within 10 seconds queues it again. With nothing queued, <kbd>x</kbd> opens the menu as on any row |

Every key can be rebound. See [Configuration](Configuration#keybindings).

## Edit and search files

<kbd>Shift</kbd>+<kbd>Enter</kbd>, or **Edit** in a file's context menu, opens the row in a new pane. The pane runs the editor from Settings, Sidebar, File editor, or `$EDITOR` when that setting is empty.

<kbd>Ctrl</kbd>+<kbd>B</kbd> <kbd>f</kbd> searches file names below the focused pane's directory. <kbd>Ctrl</kbd>+<kbd>F</kbd> does the same below the folder the rail shows, while the rail has focus. Type a name or a relative path and press <kbd>Enter</kbd>. tuios opens the rail, opens the file's folder, and selects the file.

The search stops after about 2.5 seconds and skips `.git`, `node_modules`, `.venv` and `target`. Its title says `partial` when it did not search the whole tree.

## Using it with the mouse

- Click a session to switch to it, or a pane to focus it.
- Click a session on another machine to open it, also when its link is down. *(Added in v0.10.0)* On a machine that is up, the dock says "Connecting to HOST". On a machine that is not up, tuios says "Reconnecting to HOST" and opens the session when the link comes up. The wait ends after one minute, or at once when the machine has no daemon or needs a sign-in, and tuios says why.
- When the `terminals` section is above the `sessions` section, a hover on a session row shows its panes and keeps the height of the section, so the row under the pointer does not move. *(Added in v0.10.0)*
- Click the `+` on a section header to make a session or a terminal. The `+` beside a machine makes a session on that machine.
- Right-click a row for its menu. A folder's menu has **Copy path**, which copies its absolute path.
- Right-click the header of a repository, or the row of a worktree session, and select **New worktree...** to make a worktree session. See [Worktrees](Worktrees#from-the-rail).
- Hover a row whose title is too long and it scrolls (`marquee`).
- Click a folder in the files section to walk into it (`folder_click`).

## Agent rows

The agents section lists every pane running an agent, in every session. By default it is sorted by what each one needs from you, in four groups: needs you (an approval, a question, or an error), finished and not yet seen, working, and at rest. Inside a group, rows keep the order the panes were opened, so a row moves only when what it wants from you changes.

Each row shows the pane's state glyph and its name. A row says how long it has been in its state once that is five minutes or more, or when the cursor or pointer is on it. The second line says the one thing the row's group is about:

- **Working:** what the agent is doing now, such as `Bash: go test ./...`, when its hooks report it.
- **Needs you:** a word for what it needs (`approval`, `question`, `risky`, `plan`) and what the pane asks.
- **Finished, not yet seen:** the first line of what the agent last said.
- **At rest:** nothing.

`ctx 84%` appears once the agent's context is 80% full or more, and `1 queued` at the right edge while messages wait in its [queue](Inbox-and-Review#replying-and-the-queue).

```
│ agents      2 need you
│▎▲ review          4m
│    risky · rm -rf bu…
│ ■ docs
│    Updated CHANGELOG…
│ ● api       1 queued
│    ctx 84% · Bash: go…
```

### Subagent rows

*(Added in v0.9.3)*

While a Claude Code agent has subagents at work, each subagent gets a row under its agent's row. The agent's row says how many run, such as `3 of 4 run`.

```
 agents
 ◊ lead
    claude · 3 of 4 run
    ● Research tmux
      Bash: go test ./…
    ● Audit the rail
      Read: internal/a…
    ■ Write the docs
      done · 14 tools
```

- The first line of a subagent row is what the agent asked it to do.
- The second line, on a tall section, is the tool it runs now, or how it ended.
- The mark is `●` running, `■` done, `×` failed and `○` stopped (`*`, `#`, `x` and `o` with ASCII glyphs).
- A finished row is muted. It goes one minute after the subagent ends, or five minutes after it fails.
- A click on a subagent row focuses its agent's pane. The keyboard cursor skips subagent rows.

An agent at rest whose subagents still run shows `◊` (`%` with ASCII glyphs) in the working colour, and its state reads `waiting`. The title bar and the switcher show the same mark. The daemon still keeps the pane `done`, so `wait-for` and the done alert work as before.

When the section is short, the rail first drops the finished subagent rows. Then it shows the newest few with a line such as `+2 more`. Then it shows none. It never hides an agent row to show a subagent row.

`appearance.sidebar.subagent_rows = "count"` draws only the count, such as `3 subagents`. `"tree"` draws the same rows on tree lines. The settings page has these options on its Sidebar tab. The rows need the Claude Code [integration](Agents#the-agent-reports-for-itself).

#### Shape the rows

*(Added in v0.9.3)*

Four more options change how the rows look. Each default draws the rows as shown above.

| Key | Values | Default | What it does |
|-----|--------|---------|--------------|
| `subagent_collapse` | `off`, `expanded`, `collapsed` | `off` | `expanded` and `collapsed` draw a heading line, `▾ 4 subagents`, over the rows of each agent. The value is the state at the start |
| `subagent_fields` | a comma list of `mark`, `name`, `type`, `time`, `note` | `mark,name,time,note` | The parts each row shows. `type` is the agent type, such as `Explore`. `note` is the second line |
| `subagent_max_rows` | `0` to `16` | `0` | The most lines the subagents of one agent use, the `+N more` line included. `0` means no limit |
| `subagent_hide_finished` | a duration such as `30s`, or `off` | `off` | Remove the row of a finished subagent this long after it ends |

```toml
[appearance.sidebar]
subagent_rows = "tree"
subagent_collapse = "expanded"
subagent_fields = "mark,name,time"
subagent_max_rows = 4
subagent_hide_finished = "20s"
```

- A click on the heading, or <kbd>Enter</kbd> on it, opens or closes the rows. <kbd>Space</kbd> does the same with the cursor on the agent row or on its heading. The action is `agent_subagents`, in `[keybindings.sidebar_agents]`. It does nothing without a visible heading.
- A closed heading shows `▸`. The rail keeps the state of each pane until the client stops.
- The daemon keeps a finished subagent for 60 seconds, or 5 minutes when it failed. `subagent_hide_finished` can remove a row earlier. It cannot keep a row longer than the daemon does.
- Each of the five `subagent_*` options can be set again in `[appearance.sidebar.left]` or `[appearance.sidebar.right]`, for the rail on that edge.
- `tuios set-config` and the settings page refuse a bad `subagent_fields`, `subagent_hide_finished` or `agent_rest_fold` value.

On a rail 30 columns wide or narrower, a pane running an agent is listed once, in the agents section, and the terminals section keeps the panes that run no agent. Rows that have rested longer than `agent_rest_fold` (an hour by default) fold into one `+N at rest` line. <kbd>Enter</kbd> or a click on it shows them again. A row that needs you, a working agent, the focused pane, a pane with messages queued and a pane whose agent has subagents at work never fold.

`[appearance.sidebar.agent_row]` picks which tokens a row shows, in what order, and how each is coloured. It is a table, so set it in `config.toml` rather than with `set-config`:

```toml
[appearance.sidebar.agent_row]
# the shipped list; state, host, prompt and $key are the others
tokens = ["session", "need", "harness", "name", "elapsed", "context", "subagents", "pr", "meta", "now", "message"]

[[appearance.sidebar.agent_row.elapsed.rule]]
gt = 30
fg = "warning"
```

`pr` shows the pull request of the session's worktree branch and its checks, such as `PR #12 open pass`. A `tokens` list you wrote gets no new tokens, so add `subagents` or `pr` to it to see them.

A rule has exactly one test (`equals`, `contains`, `starts_with`, `gt` or `lt`) and sets `fg`, `bold` or both. For `elapsed`, `gt` and `lt` compare minutes. The first matching rule wins, with at most eight per token.

## On a narrow rail

When a row does not fit, the rail shares its columns between the name and the other parts of the row, such as the state, the time or the queue count.

- A part is shown whole or not at all. The rail never cuts a part short.
- The parts at the right end of the row have priority. When one part does not fit, the next part can still use the space.
- The name keeps at least eight characters and an ellipsis. It then takes every column that the other parts leave.
- The harness before a name, and the branch of a session, stay only while the whole name fits beside them. When the harness goes, the session before it goes too. So `api/deploy` never reads as a harness called `api`.
- The queue count on an agent row takes the longest form that fits: `2 queued`, then `2q`.

A machine that does not answer keeps its header row. The right end of the row says why:

- `offline`, or `seen 3m ago` for a machine that answered before and then dropped off.
- `no daemon`, `no tuios` or `version` for a machine that answered and refused.
- `connecting` or `reconnecting` while TUIOS tries the link.

When messages wait for the machine, the count comes first, as in `3 queued, offline`. On a narrow rail, the row shows `3 queued`, and then the count in place of part of the name. With no messages waiting, a narrow row shows `✕` (`x` with ASCII glyphs), so a down machine does not look like one that is up. A machine that is connecting gets no mark.

## Styles

*(Added in v0.10.1)*

Three keys under `[appearance.sidebar]` set the look of the rail:

| Key | Values | What it does |
|-----|--------|--------------|
| `row_style` | `bar` (default), `marker`, `underline`, `pill` | How the rail marks the session you are on and the focused pane. `marker` draws `›` in the gutter (`>` with ASCII glyphs). `underline` underlines the name in the session's colour. `pill` puts the name on a fill of the session's colour |
| `header_style` | `auto` (default), `plain`, `rule`, `pill`, `icon` | How a section header is drawn. `auto` draws a rule after an uppercase header. `pill` puts the label on a quiet fill. `icon` puts the section's icon before the label |
| `density` | `normal` (default), `roomy` | `roomy` puts a blank row before each section header after the first. The panes do not move |

```toml
[appearance.sidebar]
row_style = "pill"
header_style = "icon"
density = "roomy"
```

A row that waits for a person keeps its attention mark in the gutter. The section icons are glyph roles: `section_sessions`, `section_terminals`, `section_agents`, `section_files` and `section_git`. With no icon, the header is plain. All three keys are on the settings page, in the Sidebar section.

## Other options

| Key | Default | Meaning |
|-----|---------|---------|
| `show_glyphs` | `true` | Agent state glyph on each row |
| `show_counts` | `true` | Pane count on each session row |
| `show_numbers` | `false` | Show the switch number before each local session name. The number is the one `switch_session_N` opens, for sessions 1 to 9 |
| `marquee` | `true` | Scroll a hovered row's long title |
| `tooltips` | `true` | Label the collapsed strip on hover |
| `file_icons` | `true` | A Nerd Font icon per file type |
| `file_icon_colors` | `true` | Draw each file icon in its type's colour |
| `folder_click` | `"navigate"` | `navigate`, `cd` (send the focused pane there) or `both`. TUIOS types a `cd` only into a shell at its prompt |
| `file_actions` | `true` | Allow create, rename, delete, copy, cut and paste |
| `file_delete` | `"trash"` | `trash` or `permanent` |
| `agent_rest_fold` | `"1h"` | How long an agent row rests before it folds. A duration, or `off` |
| `subagent_rows` *(Added in v0.9.3)* | `"rows"` | `rows`, `tree` or `count`. How an agent row shows its subagents |
| `subagent_collapse` *(Added in v0.9.3)* | `"off"` | `off`, `expanded` or `collapsed`. A heading over the subagent rows |
| `subagent_fields` *(Added in v0.9.3)* | `"mark,name,time,note"` | The parts of a subagent row |
| `subagent_max_rows` *(Added in v0.9.3)* | `0` | The most lines one agent's subagents use. `0` means no limit |
| `subagent_hide_finished` *(Added in v0.9.3)* | `"off"` | A duration after which a finished subagent leaves the rail, or `off` |
| `header_case` *(Added in v0.9.3)* | `"lowercase"` | `lowercase` or `uppercase`. Applies to every rail header |
| `background` | `""` | The rail's background: `off`, `theme` or `#RRGGBB`. Empty follows `appearance.background` |

"cd here" types a `cd` only into a pane whose shell is at its prompt. In daemon mode, the daemon does this check. TUIOS types no `cd` for a folder whose name holds a quote, a backslash or a control character. The dock says when it did not type.

All of these live under `[appearance.sidebar]`. `appearance.session_colors` gives each session its own colour on the rail, and `appearance.session_border` carries that colour onto every pane border.

> [!NOTE]
> **Older config keys**
>
> The flat `sidebar_*` keys and the `show_windows` and `show_agents` booleans still load. They are folded into `[appearance.sidebar]` and `sections` when the file is read. Use the new keys in new configs.

## Related

- **[Configuration](Configuration#the-session-rail)**: Every rail key in the config file
- **[Sessions](Sessions-and-Daemon-Mode)**: Creating, switching and resurrecting sessions
- **[Agents](Agents)**: Agent state and the glyphs the rail draws
- **[Remote Hosts](Remote-Hosts)**: Sessions on other machines in the same rail
- **[Program Status](Program-Status)**: Agent rows from any program that reports with OSC 7501
