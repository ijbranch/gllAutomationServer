# Users Guide — gllIdeAutomation

This is the **narrative** document: how to get the package into an IDE, how to talk to it, and
what to do with it once it answers. For a member, a command field, an error code or a failure by
symptom, go to [Help.md](Help.md) instead.

The premise is one sentence: **the Delphi IDE is a VCL application.** Its windows are `TForm`
descendants owning named components that publish properties and are wired to `TAction`s — the
same model your own applications use. This package starts a small server inside `bds.exe` that
exposes that model over a loopback socket, so instead of synthesising keystrokes and reading
pixels you ask the IDE what it has and tell it what to do.

The server is not part of this package: it is the shared runtime package `gllAutomationServerPkg`
(at the repository root, documented in its [`Help.md`](../Help.md)), the same one any other GITLAK host uses.
This package adds the gate that starts it inside the IDE and 22 commands only the IDE needs:
`tree_text` and the ToolsAPI set.

The server knows nothing about the IDE specifically: it walks `Screen.Forms`, so plug-in windows
appear alongside the IDE's own without the server having heard of them.

---

## 1. Build the package

Open `gllIdeAutomation.dproj` on Delphi 13. (On an older IDE, open `gllIdeAutomation.dpk`
instead and let that IDE write its own `.dproj` beside it — the `.dpk` is the real project and is
version-agnostic; the `.dproj` here is the MSBuild wrapper Delphi 13 generated. Do not commit the
one yours produces.)

**Build `gllAutomationServerPkg` first**, in all four modes: this package `requires` it, and Indy,
`vclimg` and `dbrtl` reach this package through it.

Build **all four modes** — Win32 + Win64 × Debug + Release. It is a package, and a package is only
finished when all four are built; the `.dproj` declares both platforms and both configurations.

The mode that matters for *installing* is the platform that matches the IDE:

| You launch | You install |
|---|---|
| `…\Studio\37.0\bin64\bds.exe` | the **Win64** BPL |
| `…\Studio\37.0\bin\bds.exe` | the **Win32** BPL |

A design-time package must match the bitness of the IDE loading it, and the wrong one silently
never loads.

Every build advances the build number automatically (the `.dproj`'s version info, Win64 Release
and Debug counting separately), so two builds are always distinguishable afterwards. The BPL
reports the number from before that build's bump.

> If the build stops with **two** `F2039 Could not create output file` errors and no compilation
> errors, an IDE has the package installed and is holding the `.bpl` and the `.dcp` open. See
> [Help.md](Help.md#building-fails-with-two-f2039-could-not-create-output-file-errors) — and do
> not pass `clean` in that state.

---

## 2. Install it

**Component > Install Packages > Add**, and pick the built BPL.

Do this from **`bin64\bds.exe`**. Registration is per IDE bitness: the 64-bit IDE reads
`Known Packages x64`, the 32-bit IDE reads `Known Packages`. Installing a Win64 BPL from the
32-bit IDE writes it into a key where it can never load, and the symptom is not a package error
but `Error Reading Form: Class TXxx not found` later, in an unrelated form.

`gllAutomationServerPkg` is a runtime package and is not installed itself; the IDE loads it with this
one, from the shared `Bpl\<Platform>` folder on `PATH`.

Installing starts nothing. The package is inert until you set the gate.

---

## 3. Start an IDE with automation enabled

The server runs only when `GITLAK_IDE_AUTOMATION` is `1` in the environment the IDE was launched
from. Per session:

```powershell
$env:GITLAK_IDE_AUTOMATION = '1'
Start-Process 'C:\Program Files (x86)\Embarcadero\Studio\37.0\bin64\bds.exe'
```

Or permanently, so every IDE is drivable:

```powershell
[Environment]::SetEnvironmentVariable( 'GITLAK_IDE_AUTOMATION', '1', 'User' )
```

A process gets its environment at creation, so **setting the variable after the IDE has started
has no effect.**

`tools\Start-IDE.ps1` does the launch and tells you whether the server came up. It finds the
newest installed IDE from the registry; `-Version` or `-BdsPath` chooses another, and
`-NoAutomation` starts a clean comparison IDE.

It is deliberately **not** a command-line switch: `bds.exe` parses its own command line and
treats arguments it does not recognise as files to open.

The IDE now announces itself as **`DelphiIDE`** — that is the `APP_NAME` constant in
`gllIdeAutomation.Starter`, and it is what `app_list` reports.

---

## 4. Find the instance

Each running instance writes one file to `C:\ProgramData\GITLAK\Automation\<pid>.json`:

```json
{ "app":"DelphiIDE", "pid":7948, "port":8730, "token":"{7FAF15B3-…}", "started":"2026-08-08T08:53:09+10:00" }
```

Three things to know about it:

- **Read the port from the file.** The server scans upward from 8730 for a free port, so two
  gated IDEs get different ones. Assuming 8730 works until the day it does not.
- **The token is per session.** It is a fresh GUID each time the server starts, so a cached one
  goes stale when the IDE restarts.
- **It is written with a UTF-8 BOM.** Read it with `encoding="utf-8-sig"` in Python, or
  `json.load` throws.

The file is deleted on clean shutdown. One left behind means the IDE died without cleaning up —
the name is the PID, so check the process is alive before trusting it. **This matters more than it
sounds**: the obvious way to find the IDE is to take the first file whose `app` is `DelphiIDE`,
which is exactly what `tools\read_pane.py` does, so a single corpse makes a perfectly healthy IDE
look unreachable. The server sweeps the directory on startup and deletes any `<pid>.json` whose
process has gone, which clears the common case, but a consumer should still check.

A fourth thing, if you are looking at the folder's permissions: it is created with a **protected**
DACL naming only `SYSTEM`, `BUILTIN\Administrators` and the account the IDE runs as. That is
because the file holds the token, and `C:\ProgramData` otherwise grants every local user read. An
*existing* folder is left as it is — see [Help.md §8](Help.md#8-security) for why, and for the
one-line check.

---

## 5. The smallest thing that works

One request line, one response line. From PowerShell, with nothing installed but PowerShell:

```powershell
$d = Get-Content (Get-ChildItem 'C:\ProgramData\GITLAK\Automation\*.json')[0].FullName -Raw |
     ConvertFrom-Json
$c = New-Object Net.Sockets.TcpClient( '127.0.0.1', $d.port )
$s = $c.GetStream()
$w = New-Object IO.StreamWriter( $s )
$r = New-Object IO.StreamReader( $s )
$w.WriteLine( ( @{ token = $d.token; id = 1; cmd = 'ping' } | ConvertTo-Json -Compress ) )
$w.Flush()
$r.ReadLine() | ConvertFrom-Json
```

`ping` answers `{ app, pid, version, package, exe, mainForm, server }`, where `server` is the
protocol version (`0.12`). The two version fields are **not** the same thing and the distinction is
the point: `version` is the **host's** — inside the IDE that is `bds.exe`'s, something like
`37.0.60952.8797` — while `package` is the version of the BPL holding the server, which is now
the shared `gllAutomationServerPkg` package (`1.0.0.0`), not this one. To tell which build of
`gllIdeAutomation` the IDE has loaded, read its BPL's file version (§14). If that returns,
everything from here is detail.

From Python, the whole client is ten lines — `tools\read_pane.py` carries this one:

```python
def command( port, token, **fields ):
    payload = json.dumps( { "token": token, "id": 1, **fields } ) + "\n"
    with socket.create_connection( ( "127.0.0.1", port ), timeout = 10 ) as s:
        s.sendall( payload.encode( "utf-8" ) )
        buf = b""
        while not buf.endswith( b"\n" ):
            buf += s.recv( 4096 )
    return json.loads( buf.decode( "utf-8" ) )
```

---

## 6. Find out what is open

```json
{ "token":"…", "id":1, "cmd":"tree" }
```

comes back as a shallow list of every form in `Screen.Forms`, each with `name`, `class` and
`visible`. On a stock IDE that includes `LocalVarsWindow`, `WatchWindow`, `CallStackWindow`,
`BPWindow` and `EditWindow_0`, plus the forms of whatever plug-ins are installed. Many of them
exist but are not visible until first used, so an invisible form in the list is normal.

Name a form and you get its owned components one level deep:

```json
{ "token":"…", "id":2, "cmd":"tree", "form":"LocalVarsWindow" }
```

Each component comes back as `{ name, class, path?, props }`, where `props` holds only the ten
properties `tree` bothers with — `Caption`, `Text`, `Visible`, `Enabled`, `Checked`, `ItemIndex`,
`Left`, `Top`, `Width`, `Height` — and only those the component actually publishes. Anything else
needs an explicit `get`.

**Owned by default, everything with `deep:true`.** Since protocol 0.11, `"deep":true` adds what is
reachable but not owned by the form: a frame's controls, and controls docked into the form by
something else. A `name` may be a dotted path (`fraA.edtTown`), and an unnamed component is listed
under a synthetic name (`@TButton#2`) that resolves back to it. A name that matches several
components is refused as `Ambiguous`, with the candidates' paths in `error.data.candidates`.

---

## 7. Read and write properties

```json
{ "cmd":"get", "form":"LocalVarsWindow", "name":"cbContext", "prop":"Text" }
{ "id":1, "ok":true, "result":{ "name":"cbContext", "prop":"Text", "value":"TestVisualizers" } }
```

`set` takes a `value` and **reads the property back** after writing, so the response tells you
what the property actually holds rather than what you asked for — which is how you find out that
a coerced or rejected write did not take:

```json
{ "cmd":"set", "form":"MyForm", "name":"edName", "prop":"Text", "value":"Smith" }
{ "id":1, "ok":true, "result":{ "name":"edName", "prop":"Text", "value":"Smith", "previous":"Jones", "changed":true } }
```

`previous` is what the property held before the write and `changed` compares the two, so a write
that was silently ignored is visible without a second `get`. **Both fields are omitted together**
when the property has no readable getter, or when its getter raised — so test for `changed` before
trusting it rather than treating a missing one as `false`.

`form` may be a form's `Name`, `"main"` or `"active"`; omit it and you get the main form. Omit
`name` and you address the form itself, which is how you read a form's `Caption` or `Visible`.

Only **published** properties are reachable, with two exceptions since 0.11: an unpublished
`Text` / `Caption` on a control falls back to its window text, and a `TStrings` reads and writes as
its text (`Lines`, `Lines.Count`). `prop` may also be a dotted path through object properties
(`Font.Size`). `NoProp` means the property is not published, not that you spelled it wrong — and
the failure carries `error.data.properties`, the ones the object *does* publish with their live
values, so a near-miss corrects itself without another round-trip. The full rules are in
[`../Help.md`](../Help.md).

---

## 8. Make something happen

Two commands, and the difference between them is what you are aiming at.

**`click`** fires the component's `OnClick`:

```json
{ "cmd":"click", "form":"LocalVarsWindow", "name":"lvCopyValue" }
```

If the control has no `OnClick` you get `NoOnClick`; if it has one but nothing is assigned,
`NoHandler`. Most trees, grids and panels fall into the first case — the interaction you are
trying to reproduce is mouse-position dependent, and no amount of `click` will reach it.

**`action`** executes a `TAction` — either the named component itself, or the action assigned to a
named control:

```json
{ "cmd":"action", "form":"main", "name":"actBuildProject" }
```

This is how you invoke menu and toolbar commands, because that is how they are wired. A disabled
action returns `ActionDisabled` rather than silently doing nothing.

**`keys`** types text and sends key chords to a windowed control, through the host's own message
loop — so shortcuts, `KeyPreview`, dialog navigation and the `OnKey*` events run as they would for a
real keyboard, without the IDE needing to be in the foreground:

```json
{ "cmd":"keys", "form":"main", "name":"Edit1", "text":"hello", "keys":"Ctrl+S Tab" }
{ "id":1, "ok":true, "result":{ "target":"Edit1", "strokes":7, "strokesSent":7, "completed":true, "modalOpen":false } }
```

Omit `name` to type into the form's focused control. `text` goes first, then `keys`; a chord is one
key with optional `Ctrl+` / `Shift+` / `Alt+`, chords separated by spaces or commas (the full key
list is in [`../Help.md`](../Help.md)). The control is focused first unless `focus:false`. The reply comes once every
stroke has been delivered. If a keystroke opens a modal dialog the sequence stops there —
`completed:false`, `stoppedReason:"modal"` — rather than typing into the window behind it; answer the
dialog with `dialogs` (§9).

---

## 9. Handle a modal dialog

This is the one sequencing trap worth learning before you hit it.

`click` in its default `direct` mode calls `OnClick` **and waits for it to return**. If the
handler opens a modal dialog, the handler does not return until the dialog is answered — so your
request blocks, and it looks like the IDE has hung.

Use `mode=message` instead. It posts `BM_CLICK` and replies immediately:

```json
{ "cmd":"click", "form":"main", "name":"btnSave", "mode":"message" }
{ "id":1, "ok":true, "result":{ "clicked":"btnSave", "mode":"message", "posted":true, "clicksDispatched":1 } }
```

Then answer the dialog:

```json
{ "cmd":"dialogs" }
{ "cmd":"dialogs", "button":"Yes" }
```

`dialogs` with no `button` lists the open top-level windows with their visible, enabled buttons;
with a `button` it clicks the first whose caption matches, ignoring the `&` accelerator marker
and surrounding whitespace, and returns `{ clicked, dialog, dismissed }`.

**Read `dismissed`, not just `clicked`.** `clicked` says a message was sent; `dismissed` says the
window actually went away. The two differ for a custom-drawn button — a styled control keeps a
window class containing `button`, so it is found, but its window procedure may not implement
`BM_CLICK`, and the send then succeeds while nothing happens. The server falls back to the mouse
messages every `TControl` handles and then waits briefly to see the window close, which is what
`dismissed` reports.

**Why this works while the IDE is blocked:** `dialogs` runs on the worker thread, not the VCL
thread. It enumerates windows with the Win32 API and clicks with `SendMessageTimeout( …,
SMTO_ABORTIFHUNG, 5000, … )`, so a modal loop that has blocked `Synchronize` does not stop it.
`mode=message` requires a button-class control — anything else returns `NotButton`, and a button
that is not both visible and enabled returns `NotClickable`.

`click` also takes a `count` (1 to 1000; outside that, `BadCount`) and reports `clicksDispatched`.
That is not the same number when a handler raises part-way through: in `direct` mode the raise is
caught and reported as `stoppedReason` / `stoppedMessage` rather than escaping, so you learn both
that it failed and how far it got. Note the consequence — a `direct` click never reaches
`Application.HandleException`, so use `mode=message` when the point is to exercise a global error
path.

---

## 10. Take a screenshot

```json
{ "cmd":"screenshot" }
{ "id":1, "ok":true, "result":{ "path":"C:\\Users\\…\\Desktop\\DelphiIDE-1234567.png", "width":3840, "height":2160, "area":"monitor" } }
```

The PNG is written to the Desktop and the path is returned — the *real* Desktop, resolved through
the known-folder API, so it still lands where you will find it when the Desktop is redirected to
OneDrive. Nothing cleans these up; they accumulate until you delete them. `area` chooses what is
captured:

| `area` | Captures |
|---|---|
| omitted or anything else | the monitor the app's active window is on (`area` comes back as `monitor`) |
| `"window"` | the active window's rect |
| `"virtual"` | the whole virtual screen |

Like `dialogs`, this runs off the VCL thread, so it captures a blocking dialog. It also sets
per-monitor-aware V2 on the capture thread, so the image is in **physical** pixels at the
monitor's native resolution even though the IDE is DPI-unaware.

That last point is the one to remember: **screenshot pixels are not the same coordinate space as
cursor positions.** See section 12.

---

## 11. Read the debugger panes

`get` cannot read Local Variables, Watch or Call Stack: all three are `TVirtualStringTree`, and
neither their cell text nor their selection is a published property. A virtual tree holds no text
at all; it asks its `OnGetText` handler for each cell as it paints.

**Use `tree_text`.** It stands in front of that handler for one read, makes the pane paint every
displayed row, and returns what the real handler answered:

```json
{ "token":"…", "id":3, "cmd":"tree_text", "form":"WatchWindow", "name":"WatchTree" }
```

| Pane | `form` | `name` |
|---|---|---|
| Local Variables | `LocalVarsWindow` | `LocalsTreeView` |
| Watch | `WatchWindow` | `WatchTree` |
| Call Stack | `CallStackWindow` | `CallStackTree` |

From Claude Code the same thing is `app_tree_text`. Expand a node before reading if you want its
children, since collapsed rows are never painted, and make sure the pane is on screen: a hidden
pane answers `NotOnScreen` rather than an empty list.

### The fallback: Copy Value

Each pane's popup menu items are addressable too. So the older route is: select a row with a real
mouse click, fire Copy Value, read the clipboard. It needs screen coordinates, which `tree_text`
does not.

```
python tools\read_pane.py 300 1335
'TBaseThing(Name=base)'

python tools\read_pane.py 300 1335 --name
Base
```

`--pane watch` reads the Watch window instead. The two panes **do not share naming** — Locals has
`lvCopyValue` / `lvCopyName`, Watch has `CopyWatchValue` / `CopyWatchName` — so confirm with
`tree` rather than assuming symmetry.

If Copy Value produces nothing, no row is selected: firing the popup item acts on the current
selection, and an empty selection gives an empty clipboard. `read_pane.py` primes the clipboard
with a sentinel so that "nothing was copied" and "the value is genuinely empty" do not look
identical.

**Take coordinates from a fresh screenshot every time.** Row positions shift whenever a node is
expanded or the pane is resized, and a stale coordinate reads a *different row* perfectly happily
— it does not fail, it answers the wrong question. Reading `--name` as well as the value costs one
call and catches it.

---

## 12. Clicking, and the coordinate trap

Everything above is coordinate-free. This section is only for the cases — selecting a tree row,
essentially — where a genuine mouse click is unavoidable.

**On a scaled display there are two coordinate spaces and they do not match.**

| | Space |
|---|---|
| `CopyFromScreen` screenshots | **physical** — it crops, it does not scale |
| `SetCursorPos` from a DPI-**unaware** process | **virtualised** by the scale factor |

They differ by exactly the scaling factor. Feed a coordinate read off a screenshot straight into
`SetCursorPos` from an unaware process and the click lands short of the target — **silently**.
`SendInput` returns success and nothing happens.

`tools\click.py` declares `PER_MONITOR_AWARE_V2` before touching the cursor, so both spaces are
physical. Two further points, both learned by getting them wrong:

- **Button events with no coordinates apply wherever the cursor is at that instant.** If a human
  moves the mouse between your move and your click, the click lands in their window. `click.py`
  verifies the cursor stayed put immediately before each press and aborts otherwise.
- Injecting input from PowerShell via `Add-Type` and P/Invoke may be blocked by AMSI as suspicious
  script content. Python `ctypes` is not scanned the same way.

---

## 13. The dataset commands

`dataset`, `dataset_op`, `field_get` and `field_set` come from the server's origin — driving
database applications under test — and they are why the `gllAutomationServerPkg` package requires
`dbrtl`. Against the
IDE itself they have little use, but they cost nothing and they work against any VCL application
this server is hosted in.

```json
{ "cmd":"dataset",    "name":"qryOrders", "fields":true }
{ "cmd":"dataset_op", "name":"qryOrders", "op":"edit" }
{ "cmd":"field_set",  "name":"qryOrders", "field":"Qty", "value":5 }
{ "cmd":"field_get",  "name":"qryOrders", "field":"Qty" }
```

`op` accepts exactly `insert`, `append`, `edit`, `post`, `cancel`, `refresh`, `first`, `last`,
`next`, `prior` — anything else is `BadOp`. `field_set` puts a browsing dataset into edit mode
first, and reaches values that data-aware controls hide behind unpublished properties.

`name` may be a `TDataSet` or a `TDataSource`; anything else gives `NotDataSet`, and a closed
dataset gives `DataSetClosed` — from `dataset_op`, `field_get` and `field_set`, but **not** from
`dataset`, which reports `{ dataset, active:false }` and stops there. Read `active` before you read
`recordCount`, `recNo`, `bof` or `eof`, because a closed dataset simply does not carry them.

---

## 14. Practical notes

**There is no `wait` command, and there will not be one.** Waiting is a client concern: poll `get`
on the property you care about. A blocking wait on the server would tie up the connection and,
worse, hold the VCL thread it marshals onto.

**A request always gets a reply.** A malformed envelope — a field of the wrong JSON type, an
unknown command, a bad token — comes back as an error object carrying your `id`, never as a
closed connection. The single exception is a request line over 1 MB, which is answered with
`RequestTooLong` and *then* disconnected, because the rest of that line would otherwise be read as
though it were your next request. So if you ever see a connection close without a reply, that is a
genuine fault worth reporting rather than something you did.

**The IDE is not modified behind your back.** This package reads the IDE's component model and
does what you ask; it does not adjust the IDE to suit itself. In particular it does not disable
IDE or plug-in timers: the server does that by default, for an application that might log itself
out mid-test, and the starter turns it off by calling `Start( APP_NAME, False )`.

**Know which thread a command runs on.** `dialogs` and `screenshot` run on the worker thread;
everything else is marshalled to the main VCL thread. That is precisely why those two still work
while a modal loop is blocking and the others do not. `keys` is a hybrid: it marshals only its start
onto the VCL thread, then waits on the worker thread while the keystrokes are delivered. Of this
package's own commands, `debug_run`, `debug_step` and `debug_run_to` run on the worker thread;
`tree_text` and the rest run on the main thread.

**An add-in's frame is reachable since protocol 0.11.** A frame parented into an IDE window without
being owned by it used to be invisible to the `app_*` tools; now `tree` with `deep:true` lists it
and a `name` reaches its controls. To establish that an add-in BPL is loaded at all, **enumerate the modules of the `bds.exe` process** and look for the BPL by name.
That is a fact about the process rather than about the VCL ownership graph, so it answers a
question the automation server cannot.

**The main menu is not reachable** as menu-item components; it is custom-drawn. Use `Alt`
accelerators via keystrokes, and screenshot the open menu to read it rather than guessing, since
shortcuts vary by keymap.

**Rebuild and re-register after a RAD Studio upgrade.** The BPL is version-suffixed and the
registration is per-version.

**Check which build is loaded before debugging a misbehaving one:**

```powershell
(Get-Item "$env:PUBLIC\Documents\Embarcadero\Studio\37.0\Bpl\Win64\gllIdeAutomation370.bpl").VersionInfo.FileVersion
```

**Leaving the package installed costs nothing** — it is inert unless the gate is set. The real
decision is whether to set the variable permanently: a reasonable trade on a development machine,
a poor one on a shared box. The server starts only when a host opts in; that is a discipline on
the consumer's side, not something the server package can enforce.

---

## 15. Close the IDE, use its menus, drive its debugger

These go through the ToolsAPI; [Help.md](Help.md#toolsapi-commands) has every field.

**Closing without a prompt.** The IDE's "save changes?" box is modal (in Delphi 13 a VCL form
captioned "Confirm"), so a script that reaches it waits for a person. `ide_quit` looks first:

```json
{ "token":"…", "id":1, "cmd":"ide_modified" }
{ "token":"…", "id":2, "cmd":"ide_quit", "mode":"discard" }
```

The default `refuse` fails with `Modified` and the list rather than closing. Use `discard` in
scripts: the IDE changes files merely by opening them, so `save` writes churn. This matters before
a Release package build, which fails with `F2039` while the IDE has the package loaded.  `discard`
also closes any open project group, without saving it: switching the active project is enough for
the IDE to ask about a group, and `ide_modified` cannot see that.  The answer lists the groups it
closed in `closedGroups` (since 1.2.1).

**The menu.** `ide_menu` lists the menu bar, or a branch by path; `ide_menu_click` clicks:

```json
{ "token":"…", "id":3, "cmd":"ide_menu_click", "path":"Run|Run" }
```

The click happens after the answer, so check `dialogs` next if it opens one.  While a dialog is open, the commands that
change something in the IDE are refused with `IdeAsking` (since 1.3.3), just as the dialog keeps a person from the menus:
answer it first.  After a compile with errors that is the Compile dialog, which waits for OK.

**The debugger.** A typical session against the active project:

```json
{ "token":"…", "id":4, "cmd":"debug_breakpoint_set", "file":"StepTest.dpr", "line":17 }
{ "token":"…", "id":5, "cmd":"ide_menu_click", "path":"Run|Run" }
{ "token":"…", "id":6, "cmd":"debug_state" }
{ "token":"…", "id":7, "cmd":"debug_step", "mode":"into" }
{ "token":"…", "id":8, "cmd":"debug_eval", "expr":"AValue" }
{ "token":"…", "id":9, "cmd":"debug_run_to", "file":"StepTest.dpr", "line":20 }
{ "token":"…", "id":10, "cmd":"debug_terminate" }
```

Poll `debug_state` until `current.location` appears after starting the program. `debug_step`,
`debug_run_to` and `debug_run` with a `wait` answer once the process has stopped again, and say where.

They refuse instead of waiting for nothing: `IdeAsking` while the IDE shows a prompt (its exception
notification - answer it with `dialogs` first), and, for a step, `BreakInThread` after
`debug_pause`, whose current thread is the debugger's own (`debug_threads`, then
`debug_set_thread`). `ide_quit` refuses with `Debugging` while a process is being debugged; pass
`"terminate":true` to end it first. `debug_disasm` lists the code around the instruction pointer
once a CPU window has been opened (`ide_action` with `"name":"DebugCPUCommand"`).

**Actions.** `ide_actions` with a `filter` lists what the IDE can do; `ide_action` runs one by name,
just after answering, and refuses one that is disabled:

```json
{ "token":"…", "id":11, "cmd":"ide_actions", "filter":"run" }
{ "token":"…", "id":12, "cmd":"ide_action", "name":"RunRunCommand" }
```

**Files and projects.** `ide_open_file`, `ide_modules`, `ide_save` and `ide_close_module` (with the
same `refuse` / `save` / `discard` choice as `ide_quit`); `ide_projects` and `ide_set_project` choose
the project Compile, Run and the debugger act on.

## 15a. The form designer

```json
{ "token":"…", "id":13, "cmd":"ide_designer_show", "file":"D:\\Work\\Unit1.pas" }
{ "token":"…", "id":14, "cmd":"ide_designer_select", "names":["Button1","Timer1"] }
{ "token":"…", "id":15, "cmd":"ide_designer_selection" }
{ "token":"…", "id":16, "cmd":"ide_designer_screenshot", "maxWidth":1200 }
{ "token":"…", "id":17, "cmd":"ide_view_as_text", "file":"Unit1.pas" }
{ "token":"…", "id":18, "cmd":"ide_view_as_form", "file":"Unit1.dfm" }
```

A form is named by its unit or its `.dfm`, or `.` for the module in front. Selecting the form itself
(`ide_designer_deselect`) is what the designer means by nothing selected. While a form is shown as
text its unit is closed and the `.dfm` is a module of its own, so the editor and `ide_modules` name
the `.dfm`; text the IDE cannot read puts up a modal "Error creating form" box when it is shown as a
form again - look with `dialogs`.

---

## 16. Where to go next

| You want | Read |
|---|---|
| a registered command's (`tree_text`, `ide_*`, `debug_*`) exact fields, or its error codes | [Help.md](Help.md) |
| a built-in command's fields, addressing, the protocol or its error codes | [`../Help.md`](../Help.md) ([GitHub](https://github.com/ijbranch/gllAutomationServer)) |
| why the package exists and what the tools do | [README.md](README.md) |
| what changed and when | [CHANGELOG.md](CHANGELOG.md) |
