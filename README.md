<p align="center">
  <img src="images/femida.png" width="512" height="512" alt="Femida logo">
</p>

<h1 align="center">Femida</h1>

<p align="center">
  <a href="https://github.com/eesuck1/femida-releases/releases/latest/download/femida.exe"><b>Download for Windows</b></a>
</p>

Femida is a task tracker for Windows. We wrote it in C for our own team at ZeroKnots Tech. It's one 3 MB file that runs without installation.

![Board with tasks in columns by status](images/board.png)

Tasks belong to tracks, for example development, bugs or marketing, and each track has its own numbering. You can look at them as a list or drag them between columns on a board. A task has a status, a priority, an assignee, a due date, a description and comments.

Hold a card to select several tasks and change, move or delete them together. Ctrl+Z takes back the last action. Deleted tasks stay in the trash for 14 days.

![List of tasks grouped by status](images/list.png)

Changes sync between computers while you work. If the connection drops, Femida keeps your edits and sends them when it's back.

![Task with its description, comments and properties](images/card.png)

The interface is in Ukrainian, and only company accounts can sign in. When a new version comes out, Femida shows a card with an update button. It checks the signature of the file before installing it. On the first start Windows may warn about an unknown publisher, because we don't have a code signing certificate yet.

This repository has the builds only. The source code is private.
