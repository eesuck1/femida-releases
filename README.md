<p align="center">
  <img src="images/femida.png" width="512" height="512" alt="Femida logo">
</p>

<h1 align="center">Femida</h1>

<p align="center">
  <a href="https://github.com/eesuck1/femida-releases/releases/latest/download/femida.exe"><b>Download for Windows</b></a>
</p>

Fast task tracker for teams. Written in C, one 6 MB exe, no installation. _Application still in beta, so there can be bugs, also we have not created a certificate yet so Windows Smart Screen will show up_.

Drag a card, create a task, look at what waits for what on the graph, then open a card and the list.

![Femida in use](images/femida.gif)

Switch the theme, connect Claude and it adds its own task, then commit two tasks together and find the commit in their cards.

![Theme, Claude and Git in Femida](images/femida_git.gif)

|||
|--------------|--------------------------------------------------------------------------------|
| Views        | board, list, graph of tasks that wait for each other                           |
| Tasks        | status, priority, assignee, due date, categories, comments, history of changes |
| Text         | markdown, checklists, links, @mentions                                         |
| Teams        | several teams, each with its own tracks and numbering                          |
| Bulk edit    | select many tasks, change, move or delete them at once                         |
| Templates    | new tasks filled in one click, duplicating                                     |
| Undo         | undo and redo, trash for 14 days                                               |
| Sync         | live between computers, works offline                                          |
| Self-hosting | your computer can be the server, no account needed                             |
| Languages    | English, Ukrainian                                                             |
| Git          | history, changes, commit, push and pull, commits are linked to tasks           |
| Themes       | light, dark, same as Windows                                                   |
| AI agents    | MCP server for Claude Code, works with Femida open or closed                   |

## Speed

Measured with 10,000 tasks on a Ryzen 5 3600 and RTX 4060.

|||
|--------------------------------------|--------|
| Start                                | 0.3 s  |
| Board, one frame                     | 0.6 ms |
| List, one frame                      | 0.5 ms |
| Graph of 500 linked tasks, one frame | 2.1 ms |
| RAM                                  | 108 MB |
| CPU when idle                        | 0%     |

## Claude Code

Open the menu under the name Femida, press Connect Claude and start a new Claude Code session. It can find, read, create, change, comment and link tasks as a separate member of the team, but can't delete them. Changes to tasks can be undone with `Ctrl+Z` while Femida is open.

For other MCP clients the command is `femida.exe --mcp`.

## Requirements

64-bit Windows 10 or newer, any x64 processor, 150 MB of RAM, a video card with OpenGL 3.3.

Google sign-in works only for our company accounts for now.

The Git page needs [git](https://git-scm.com) installed.

Made with [raylib](https://github.com/raysan5/raylib), [curl](https://github.com/curl/curl), [nanosvg](https://github.com/memononen/nanosvg), [Inter](https://github.com/rsms/inter) and [Lucide](https://github.com/lucide-icons/lucide), the JSON reader follows [simdjson](https://github.com/simdjson/simdjson). Their licenses are in [LICENSES.txt](LICENSES.txt).

Only builds are here, the source is private.
