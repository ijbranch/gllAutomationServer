# gllAutomationServer — Help

In-app automation server for **unattended GUI testing** of VCL applications. An external agent (the `gitlak-mcp` `app_*` tools) drives and asserts on a running app — clicking, typing, reading/writing properties, answering modal dialogs, inspecting datasets, and screenshotting — over a loopback socket, with no human at the keyboard. It operates on the live VCL component model (not pixels), so it is coordinate-free, DPI/monitor-independent, and works on any build including an EurekaLog-packed one (it needs no debug symbols).

This file is the lookup reference.  Task-by-task walkthroughs are in [Users Guide.md](Users%20Guide.md), and the change record is `CHANGELOG.md`.

> **hook = act, debugger = dissect.** This complements a debugger (GITLAKMCP's private `dbg_*` tools, or any other): the hook *drives* the app like a user; the debugger inspects breakpoints/stack/memory.

**Hosts.** Two kinds use this one unit:

- **Applications** (the 27 DBiWorkflow VCL apps) link it statically through the library path and start it on `/AUTOMATION`.
- **gllIdeAutomation** (`gllIdeAutomation\` in this repository) loads this package into the Delphi IDE through its `requires` clause, starts it on `GITLAK_IDE_AUTOMATION=1`, and adds its ToolsAPI and `tree_text` commands with `RegisterCommand`.

Until 2026-10-13 the unit lived in GITLAKLib with a renamed, hand-synced copy in gllIdeAutomation. See the `CHANGELOG.md` entry for 1.0.0.

---

## When to use

- Drive an app end-to-end unattended (auto-login → navigate → assert → screenshot).
- Assert on real state behind the UI (a dataset field, a control property) rather than reading pixels.
- Answer a modal dialog that is blocking the app.
- Exercise keyboard behaviour: shortcuts, `KeyPreview`, Tab-out validation.

## When NOT to use

- Low-level/crash analysis — use a debugger.
- Pixel-perfect visual regression — `screenshot` is confirmation only.

---

## Gating — an explicit opt-in, and nothing else

An application references the unit **unconditionally, in BOTH Release and Debug**, and starts it only on an explicit opt-in. One line per app, in the `.dpr`:

```pascal
if FindCmdLineSwitch( 'AUTOMATION' ) then
  TAutomationServer.Start( 'DBiScheduledEvents' );
```

**Why there is no compile-time gate (removed 2026-08-10):** Release is the configuration actually deployed, and the one that produces the EurekaLog reports — and it was the only configuration that could not be driven or inspected.

**What that means for exposure — stated honestly:**

- **No switch ⇒ nothing exists.** `Start` is never called, so no listener is created and no discovery file is written. A normally launched build behaves exactly as it did before.
- **When it *is* started it is loopback-only and token-authenticated** — `127.0.0.1` only, and every request must carry the per-session GUID token from the discovery file, else `Unauthorised`.
- **The real delta:** a deployed exe *contains* the server code, so anyone who can already launch that exe on that machine with an extra command-line switch can drive it. It is not a remote exposure, and it grants nothing that running the app interactively on the same box does not.

> **EurekaLog note:** a `build_project`/MSBuild exe links EurekaLog but is **not** injected, so the *first* runtime exception trips EL's *"options not on board"* fatal dialog. Before running, `ecc32`-post-process the exe, or use an IDE build, which injects EL automatically. The injected exe is packed (no source-level debugging) but the server drives it fine.

---

## Starting it in a host

Each host starts the server on its own opt-in switch: an application on a command-line switch such as
`/AUTOMATION` (see *Gating* above), gllIdeAutomation on the `GITLAK_IDE_AUTOMATION=1` environment
variable.  A host may also add its own unattended test login, so that a suite can get past a login
form; that is the host's business, with its own controls, and is not part of this library.

An application links the unit statically through the library path, so after a change here rebuild this
package (all four modes) and then the application; `ping`'s `server` field says which protocol version
a host is running.

---

## Transport, discovery & auth

- **Transport:** loopback TCP (`127.0.0.1`, port auto-scanned from `8730`), newline-delimited JSON — one JSON object per line, request and response (Indy `TIdTCPServer`).  Developed and tested with Indy 10 from GitHub (our fork gllIndy10), which is preferred; the Indy that ships with Delphi should work fine too, since it has every Indy call used here, but it lacks the fix for a hang when `TIdTCPServer` shuts down (Indy #699 / PR #700, merged after Delphi 13 shipped), so an app could occasionally hang on exit.  The reasons are in `README.md` § Requirements.
- **Discovery:** each running instance writes `C:\ProgramData\GITLAK\Automation\<pid>.json` = `{ app, pid, port, token, started }`, a **fixed, account-independent** directory. Deleted on clean shutdown; stale files of dead processes are swept on start. When the server creates the directory it gives it a **protected DACL** (SYSTEM, Administrators and the current user only), because the file holds the session token.
- **Auth:** a per-session GUID **token**. Every request must carry it; bad/missing token → `Unauthorised`.
- **Every request gets a reply**, carrying the request's `id`, the pre-dispatch failures (`Unauthorised`, `BadRequest`, `RequestTooLong`) included. A wrongly typed envelope field is treated as absent (`"id":"abc"` gives `id` 0), and an exception anywhere in the marshalled body comes back as `Internal`, never as a closed connection.
- **A request line is at most 1 MB.** A longer one is answered `RequestTooLong` and the connection closed.

```json
{ "token":"…", "id":1, "cmd":"set", "form":"active", "name":"edtUserID", "prop":"Text", "value":"USER01" }
{ "id":1, "ok":true, "result":{ "name":"edtUserID", "prop":"Text", "value":"USER01" } }
{ "id":1, "ok":false, "error":{ "code":"NoComp", "message":"component \"x\" not found on LogInForm" } }
```

### Addressing a form (`form`)

A form `Name`, `"main"` (→ `Application.MainForm`), or `"active"` (→ `Screen.ActiveForm`). Omitted = `main`.

### Addressing a component (`name`) — 0.11

Omitted = the form itself. Otherwise, in this order:

1. **A name the form owns** (`form.FindComponent`) — the common case, and the only one before 0.11.
2. **A name reachable from the form** — a frame's control (owned by the frame, not the form), or a control **docked in** from elsewhere (parented into the form, owned by something else; an add-in's frame in the IDE). One match resolves; **several match → `Ambiguous`**, with `error.data.candidates` listing a path that reaches each.
3. **A dotted path** — `fraAddress.edtTown`: each step is found inside the previous one the same way.
4. **A synthetic name** — `@TButton#2`: the second unnamed `TButton`, numbered per class in a fixed order (the form's own components in `Components` order first, then what they own, then docked controls). `tree` reports unnamed components under these names, and they resolve back to the same component.

### Addressing a property (`prop`) — 0.11

- A published scalar property: `Caption`, `Enabled`, `ItemIndex`.
- **A dotted path through object properties:** `Font.Size`, `Margins.Left`. A step through a scalar → `NotObject`; through an unassigned object → `NilObject`.
- **A `TStrings` reads and writes as its text:** `Lines` and `Lines.Text` are the same thing; `Lines.Count` reads the count (read-only, `ReadOnlyProp` on a write). Before 0.11 `Lines` returned the object's address as a number.
- **An unpublished `Text` / `Caption` on a control** falls back to its window text — `TMemo.Text`, which TMemo does not publish.
- A path that ends on any other object (`Font`) → **`NotScalar`**, with that object's properties in `error.data.properties`.
- A `NoProp` failure lists the properties of the object where the step failed; object-typed ones are flagged `nested:true` (no value), so the caller knows it can reach into them.  Assigned events are listed with their handler as the value; unassigned ones are left out.
- **An event (0.15)** reads as the handler it is wired to: `prop:"OnClick"` → `value:"TfrmMain.btnSaveClick"`, with `handler:{ class, method, unit }` beside it.  `class` and `unit` are those of the class that DECLARES the handler, so one inherited from a base form names the base form.  A handler assigned in code from a private method has no name to find (the method table lists published methods only): `TfrmMain.<unpublished method>`, `method:null`.  A hand-built handler with no object reads `<procedure at $…>`, one whose object is not a live object `<handler at $…>`, both with null names.  An unassigned event reads `value:null`, with no `handler`.  Read-only: `set` refuses it as `ReadOnlyProp`.
- **`@events` (0.15)** reads every assigned event of the component itself (not of a nested object: `Font.@events` is `NoProp`) as one object, `{ OnClick:"TfrmMain.btnSaveClick", … }`.  Read-only.  In a `NoProp` listing, events come after every property.

---

## Command reference

**`readOnly` (0.17).**  Any request may carry `"readOnly":true`.  The server then runs only a command that reads and refuses any other with `NotReadOnly` before it runs, so a client can be allowed to look and not act (GxInspect's `QUERY`).  Reading: `ping`, `info`, `commands`, `tree`, `get`, `control_at`, `check`, `dialogs` (only the listing: with `button` or `buttonHwnd` it clicks, and is refused), `field_get`, `dataset`, `screenshot` (without `path`, which could overwrite a file); a registered command is reading when it was registered `acaRead`.  An unknown command is `UnknownCmd`, refused before dispatch, so a built-in missing from the table fails closed.  `readOnly` that is not a Boolean is `BadRequest`, never read as false.  `commands` lists which is which.

| cmd | fields | result / effect |
|---|---|---|
| `ping` / `info` | — | `{ app, pid, version, package, exe, mainForm, server }`. `version` is the host exe's; `package` is the module holding this unit (this package's BPL inside the IDE, otherwise the exe again); `server` is the protocol version (`0.17`) |
| `commands` | — | (0.17) every command this server answers → `{ commands:[ { name, builtIn, readOnly, thread?, note? } ] }`: the built-ins first, then the registered ones by name (`thread` is `main` or `worker`). A registered name a built-in already answers is left out: it never runs |
| `check` | `form?`, `name?` | (0.17) layout problems on a form, or under one windowed control of it (`name`) → `{ form, name, checked, count, truncated, findings:[ { kind, name, class, bounds:{left,top,width,height}, … } ], note }`. `kind`: `overlap` (two visible siblings share pixels; touching edges do not count; with `other`, `otherClass`, `otherBounds`), `outside` (reaches beyond its parent's client area; with `parent`, `clientWidth`, `clientHeight`; a scroll box's children are exempt, a form's are not), `clipped` (a label, button, check box or radio button whose caption is wider than the control; with `text`, `needed`; an AutoSize or WordWrap one is not measured), `zeroSize` (visible with no width or height). Only visible controls are looked at, and nothing inside a hidden container (an inactive tab page). At most 500 findings (`truncated`). `clipped` is an estimate (the text's width in the control's font plus a fixed margin, after GxInspect's `CHECK`): a style can draw with other margins, so confirm one on a screenshot.  An overlap can be meant (a bevel framing controls); a control named in `name` is checked even when hidden; a form showing a scroll bar is treated as a scroll box. Read only |
| `close` | — | (0.14) closes the app through its own close path: `MainForm.Close` (so `OnCloseQuery` / `OnClose` run), started only once the reply `{ closing, mainForm }` has been written, so the reply is never lost to the exit; with no main form, `Application.Terminate`. A prompt such as "save changes?" can keep it open. Refused inside the IDE (`HostedInIde`), which `ide_quit` closes. Needed because a console host has no `TApplication` window to post `WM_CLOSE` to |
| `tree` | `form?`, `deep?` | no form → `{ forms:[{name,class,visible}] }`; with form → `{ form, class, components:[{name,class,path?,props}] }` — the form's own components, plus with `deep:true` everything reachable (frame controls, docked controls). An unnamed component is listed under its synthetic name; `path` appears where the plain name is not what reaches it. Key published props: Caption/Text/Visible/Enabled/Checked/ItemIndex/bounds |
| `get` | `form?`, `name?`, `prop` | `{ name, prop, value }`, plus `handler` for an assigned event — see *Addressing a property*. On `NoProp` the failure carries `error.data` = `{ properties:[{name,type,value \| nested}], total, truncated }` |
| `set` | `form?`, `name?`, `prop`, `value` | writes the property and reads it back → `{ name, prop, value, previous, changed }`. `changed:false` = it already held that value, so an `OnChange` almost certainly did not fire; the write is **not** elided. `NoProp` carries the **writable** property list |
| `click` | `form?`, `name`, `mode?`, `count?` | `mode=direct` (default) fires the component's `OnClick` — the reply waits for the handler; `mode=message` posts `BM_CLICK` (button-class controls only; visible+enabled required) and replies **before** the click runs, so a modal-opening handler can't block the command. Reply carries `mode` (+ `posted:true`), `clicksDispatched`. `count` (1..1000) repeats the click in one round-trip |
| `click_at` | `form?`, `name`, `x`, `y`, `shift?` | (0.13) a real left click at a point of a control, in its **client** coordinates: `WM_MOUSEMOVE`, `WM_LBUTTONDOWN`, `WM_LBUTTONUP` posted to whatever window lies at that point (a child window on top of the control gets it, as with a real mouse) → `{ clicked, x, y, shift, reaches }`, `reaches` naming what is at the point. Replies **before** the click is handled. `shift` is `Shift`, `Ctrl` or `Shift+Ctrl`; it travels in the messages' key flags, where the VCL's mouse events read it — code calling `GetKeyState` does not see it. For a click on a control as a whole, `click` is simpler. Codes: `OutsideControl`, `NotClickable` (the control, or the window at the point or one it sits in, hidden or disabled — a modal in front disables it), `NoWindow`, `NotVisual`, `BadRequest` |
| `control_at` | `form?`, `name?`, `x`, `y`, `origin?` | (0.16) which control is at a point — read only, nothing is clicked. `x`, `y` are in the named control's **client** coordinates (no `name`: the form's), or with `origin:"window"` counted from its outer window's top left, the frame included, as a `screenshot` of it shows it (divide back out any `maxWidth` scaling first; a control partly scrolled out of its window is screenshotted cropped, so its pixels no longer start at its own top left, and a minimised form has no client area to point at). Found as a real mouse finds it: through the visible windows on top there, so a control on a hidden tab page is never the answer, then any graphic control drawn there. Unlike `click_at`, a disabled control (a `TLabel`, a greyed button) is an answer too → `{ vcl:true, name, class, path?, props, form, addressable, text, textTruncated?, innerWindow?, clickable, x, y }`: `name` is the one `tree` lists (`@TClass#N` when unnamed); while `addressable`, give `path` when present (empty for the form itself, so leave `name` out) and otherwise `name` as `name` in every other command, with `form`; `innerWindow` is the class of a window inside the control that the point is on (a combo box's `Edit`), which the VCL did not create; `text` is what a user reads (caption or text, at most 256 characters); `clickable` whether a user could click it there; `x`, `y` the point in client coordinates. A window that is no VCL control's → `{ vcl:false, class, text, clickable, x, y }`. Errors: `NotShowing`, `OutsideControl`, `NoWindow`, `NotVisual`, `BadRequest` |
| `drop_files` | `form?`, `name`, `files`, `x?`, `y?` | (0.13) drops files on a control as if dragged there from Explorer: `WM_DROPFILES` is posted to the nearest window up the chain that accepts files (`WS_EX_ACCEPTFILES`, which `DragAcceptFiles` sets), with the drop point (default: the control's centre) in that window's client coordinates → `{ dropped, target, x, y }`. `files` is an array of full paths, each of which must exist. Not reached: a control that takes files only through OLE drag and drop (`RegisterDragDrop`). Codes: `NoDropTarget`, `NoFile`, `BadRequest`, and `click_at`'s |
| `action` | `form?`, `name` | executes a `TBasicAction` by name, or the `Action` assigned to a named control. Refuses a disabled action (`ActionDisabled`) |
| `keys` | `form?`, `name?`, `text?`, `keys?`, `focus?`, `timeoutMs?` | (0.10) types `text`, then sends `keys` chords, to a windowed control (no `name`: the form's focused control) through the app's own message loop, and answers once delivered: `{ target, strokes, strokesSent, completed, modalOpen, stoppedReason? }`. See *Keyboard input* |
| `dialogs` | `button?`, `buttonHwnd?`, `hwnd?`, `modalOnly?`, `wait?` | With neither `button` nor `buttonHwnd` → `{ windows:[ { hwnd, class, caption, owned, enabled, modal, texts, textsComplete, buttons:[ { text, id, enabled, hwnd, clickable } ] } ], mainThreadBusy }` — the open top-level windows (only the `modal` ones with `modalOnly:true`) and their **visible** buttons. `modal`: visible, enabled, and a Win32 dialog (`#32770`) or owned by a window it disabled — what is waiting to be answered (a known limit: a modeless window owned by the same window that a Win32 message box disabled reads as modal too, since from outside the two look alike; the click then still refuses rather than guesses, because two modal matches are ambiguous). `clickable`: the button and every window it sits in visible and enabled (`enabled` is the button's own state alone). `texts`: the window's static texts — a message box's message, a VCL `TStaticText` (matched by the system class they are built on); a VCL `TLabel` has no window and is not read. The reads share a 0.5 s budget per window; `textsComplete:false` means it ran out or a text was cut at 4096 characters. `mainThreadBusy`: the main thread did not answer in 0.5 s, asked BEFORE the listing — a dialog may be on its way, so ask again. With `button` → clicks the ONE clickable button of that caption (`&` and case ignored; `hwnd` narrows the search to one top-level window); with `buttonHwnd` → clicks exactly that button, which is how to reach one of two same-caption buttons in one window. When several windows match, the one in a `modal` window wins; only several modal matches, or several in one window, are refused. Reply → `{ clicked, dialog, hwnd, buttonHwnd, dismissed, outcome, method }`. The click is **posted once**: `BM_CLICK` (`method:"bmClick"`) to a button built on the system `Button` class, the mouse messages (`"mouse"`) to one that is not, e.g. a styled `TStyledButton`. `outcome` is judged once the main thread has **handled** the click (a marker posted behind it says so), then for up to 1.5 s: `gone` (the window was destroyed or hidden; `dismissed:true`), `covered` (still up with something modal on top), `unchanged` (still up and enabled: nothing came of it, or the button does not close its window), or `pending` — the click was still queued or running after `wait` ms (default 5000, at most 60000): do NOT click again, ask `dialogs` later. Handles are reused, so `unchanged` means only that something is still waiting. Codes: `NoButton`, `NotClickable` (the only matches cannot be clicked; listed in `error.data`), `AmbiguousButton` (listed with each `hwnd` — pass one back as `buttonHwnd`), `NoWindow` (`hwnd` is not a top-level window of this process, or `buttonHwnd` not a button of it), `BadRequest` (a handle that is not a number, or a `buttonHwnd` outside the `hwnd` given). Until 0.13 a click went to the first match anywhere, checked only the button itself, and was sent twice (see `CHANGELOG.md`) |
| `field_get` | `form?`, `name`, `field` | `{ dataset, field, type, isNull, value }` — `name` is a `TDataSet` or `TDataSource` |
| `field_set` | `form?`, `name`, `field`, `value` | `{ dataset, field, state, isNull, value }` — writes the field (JSON `null` clears it), putting a **browsing** dataset into edit mode first; an existing insert/edit is left alone and nothing is posted. Writes the data directly, so control-level `OnExit` / validation does **not** run — use `keys` for that path |
| `dataset_op` | `form?`, `name`, `op` | `{ dataset, op, state, recNo }` — `op` = `insert` `append` `edit` `post` `cancel` `refresh` `first` `last` `next` `prior` (else `BadOp`). Needed because `TwwNavButton` does its dataset work in the navigator, not in `OnClick` |
| `dataset` | `form?`, `name`, `fields?` | `{ dataset, active, recordCount, recNo, bof, eof }`; `fields:true` adds the current record's values |
| `screenshot` | `form?`, `name?`, `area?`, `maxWidth?`, `path?` | PNG saved to `path` (0.14: a local drive path `X:\...` - not relative, drive-relative, UNC or a device path - ending `.png`, in a folder that exists, replacing any file there, else `BadPath`), or else to the real **Desktop** (Known Folder API) → `{ path, width, height, area, target?, renderer?, sourceWidth?, sourceHeight? }`. **Render mode** (0.12) — with a `name`, or a `form` and no `area`: the target's top-level window is rendered as it paints itself and the target cropped from it, at the host's own logical size, so it is legible at full detail and **correct even when the window is covered or off-screen**; `area` is `control` or `form`, `renderer` is `dwm` (or `paintTo`, a weaker fallback that may miss a form's child windows). **Capture mode** — otherwise: screen pixels of the monitor the active form/dialog is on, `area:"window"` that window, `area:"virtual"` the whole desktop — whatever is in front of the app is what you get. `maxWidth` scales either down proportionally (`sourceWidth`/`sourceHeight` then give the original). See *Screenshots* below |

**Error codes:** `Unauthorised`, `UnknownCmd`, `NotVisual`, `OutsideControl`, `NoWindow`, `NoDropTarget`, `NoFile`, `AmbiguousButton`, `NotShowing`, `NoForm`, `NoComp`, `Ambiguous`, `NoProp`, `NotObject`, `NilObject`, `NotScalar`, `ReadOnlyProp`, `NoOnClick`, `NoHandler`, `NotButton`, `NotClickable`, `BadMode`, `BadCount`, `NoAction`, `ActionDisabled`, `NotDataSet`, `DataSetClosed`, `NoField`, `ReadOnlyField`, `BadOp`, `NoButton`, `CaptureFailed`, `BadKeys`, `Busy`, `NotTypable`, `Blocked`, `BadRequest`, `RequestTooLong`, `Internal`. A failure may carry `error.data` (`NoProp`, `NotScalar`, `Ambiguous`).

### ⚠ `click mode=direct` is an exception firewall — the global error path never runs

`direct` mode invokes `OnClick` **inside** the command, so an exception the handler raises is caught here and reported as `stoppedReason: "exception:<ClassName>"` + `stoppedMessage`. It never reaches `Application.HandleException`, so **EurekaLog does not fire, no `.elp` is written, and no error dialog appears** — a result that reads exactly like a broken crash handler. **To exercise a global error path, use `mode=message`:** the posted `BM_CLICK` runs the handler from the app's own message loop, so the exception takes the route it would from a real user click.

### Screenshots: render, don't capture

Capture mode copies screen pixels, so a window behind another — your editor, a tooltip — or off-screen comes out as whatever is in front of it, with no error. Render mode asks the window to paint itself instead:

- The main thread only **plans**: it resolves the target and works out its top-level window and the target's rectangle inside it, in the host's own DPI space.
- The **worker thread** then calls `PrintWindow( root, dc, PW_RENDERFULLCONTENT )` — DWM's rendering of the whole window, frame and every child — into a **32-bit** bitmap, and crops the target out. Measured 2026-10-13, each of these silently fails: calling `PrintWindow` from the window's own thread (DWM returns FALSE: the window has to repaint and its thread is busy running the caller); the classic `PrintWindow` on a VCL child control (TRUE, blank image); a 24-bit bitmap (TRUE, blank image); and a VCL bitmap canvas used off the main thread without `Canvas.Lock` (the VCL reclaims its DC).
- DWM refuses a child window, so a control is always cropped from its top-level window's rendering — windowed or not, a `TLabel` included.
- **A non-interactive window station** (a process launched from a service, in Session 0) paints no window: render mode returns a blank image there. Real applications run in a user session; the test suite's render tests ignore themselves on such a station ( `GllDUnitX.Station.RequireInteractiveStation` ).  GITLAKMCP's `test_run` runs the suite on a hidden desktop of the interactive station instead ( `[TestRunner] DesktopTargets` ), so there they run.
- Render mode synchronises its planning onto the main thread, so it waits while a native dialog blocks that thread; capture mode does not, and is the one to use then.
- Errors: `NotVisual` (not a control), `NotShowing` (hidden, on a hidden parent, or outside its window).

### Keyboard input (`keys`)

Chords are separated by spaces or commas, each one key with optional `Ctrl+` / `Shift+` / `Alt+`: `A`-`Z`, `0`-`9`, a single character the layout types with at most Shift, `F1`-`F24`, `Enter` `Return` `Tab` `Esc` `Escape` `Space` `Backspace` `Delete` `Del` `Insert` `Ins` `Home` `End` `PgUp` `PgDn` `Up` `Down` `Left` `Right` `Plus` `Minus` `Comma` `Period` `Apps`. `text` goes first, then `keys`. `focus` (default true) focuses the control first, firing the previous control's `OnExit` and this one's `OnEnter`. `timeoutMs` default 5000, clamped 100..60000.

Each stroke sets the main thread's keyboard state (the modifiers VCL reads through `GetKeyState`; Caps Lock cleared), posts the key-down and key-up to the control, and posts a step marker to the server's **own hidden window**, reposted once so the `WM_CHAR` that `TranslateMessage` queues lands before the next stroke. (Before 1.0.0 the marker went to `Application.Handle`; a host without an application window — a console test runner — stalled after one stroke.) Because the messages run through the app's own loop, `Application.OnMessage`, `KeyPreview`, menu/action shortcuts, Tab/Enter/Esc dialog navigation and `OnKeyDown`/`OnKeyPress`/`OnKeyUp` all fire as for a real keyboard — no global input, no need for the app to be in the foreground. The saved keyboard state is restored at the end.

- Text is typed with the key (plus Shift) the current layout uses for each character; one no key produces without Ctrl/Alt is posted as a bare `WM_CHAR` (`OnKeyPress` only). A line break is typed as Enter.
- A stroke that opens a modal window is caught at the next step (the target's form is disabled): the sequence stops with `stoppedReason:"modal"`, the modifiers are released, and nothing is typed into the control behind it. Answer the modal with `dialogs`.
- One sequence at a time (`Busy`). An Alt chord that opens a menu enters the menu's own modal loop and is best-effort.
- Errors: `BadKeys` (nothing to send, > 4096 strokes, unknown key, modifiers with no key), `NotTypable` (not windowed, or not visible+enabled), `Blocked` (a modal window is already open over the form).

---

## Threading model (important)

Most commands touch the VCL, which is not thread-safe, so they are marshalled from the Indy worker thread to the **main VCL thread** via `TThread.Synchronize`. A VCL `ShowModal` keeps pumping `CheckSynchronize`, so these still work while a *VCL* modal form is up.

A **registered** command runs where it was registered to: `actMainThread` (the default) is marshalled like the built-ins, and `actWorkerThread` runs on the worker for a handler that must wait on the main thread.

**`keys` runs on the worker thread but synchronises its start** (resolve, validate, focus), then waits there while the main thread delivers the strokes.

**`dialogs` and `screenshot` deliberately run on the worker thread (no `Synchronize`)** — pure Win32 / GDI. A native `TaskDialog` / `StyledTaskDialog` / EurekaLog dialog runs its own message loop that **never** pumps `CheckSynchronize`, so `Synchronize` would deadlock. `dialogs` clicks via `SendMessageTimeout(BM_CLICK, SMTO_ABORTIFHUNG)` and reads text the same way (`GetWindowText` has **no timeout** against a same-process hung thread); `screenshot` BitBlts from the desktop DC.

- **Visible-button filter:** styled `TaskDialog`s ship every possible button as a hidden child window — `dialogs` only lists/clicks visible, enabled buttons.
- **High-DPI capture:** `screenshot` sets its own thread to `PER_MONITOR_AWARE_V2` so it captures at native resolution. This affects only the capture thread.

**Idle timers.** Unless the host passes `ADisableIdleTimers = False` to `Start`, every command that touches the VCL first disables components whose class name contains `IDLETIMER`, so an application cannot log itself out mid-test. gllIdeAutomation passes `False`: the IDE's timers belong to its plug-ins.

---

## Test side — `gllAutomationServer.Client` (0.14)

A DUnitX suite drives an app with no AI in the loop:

```pascal
var oApp := TAutomationApp.Launch( 'C:\Apps\MyApp.exe' );             // adds /AUTOMATION, waits for the advertisement
try
  oApp.SetProp( 'LogInForm', 'edtUserID', 'Text', 'USER01' );
  oApp.Click( 'LogInForm', 'btnOK' );
  Assert.IsTrue( oApp.WaitForProp( 'main', '', 'Caption', 'MyApp', 10000 ) );
finally
  oApp.Free;                                                          // Close: the close command, else terminate
end;
```

- **`TAutomationApp`**: `Launch` / `Attach` (name or PID), `Close`, `Call` (any command); `Attach` by a name several apps share refuses to guess, and one method per common command: `GetProp`, `SetProp` (returns whether the value changed), `Click` (a handler that raised fails it with `HandlerRaised`), `ClickAsync` (`mode=message`, for a click that opens a modal), `ExecuteAction`, `SendKeys`, `ModalDialogs`, `ClickDialogButton`, `FieldGet`, `FieldSet`, `DatasetOp`, `WaitForProp` (client-side polling) and `Screenshot` (to a path of the test's choosing).
- **Errors:** a server error raises `EAutomationCommandError` with the server's `Code` and `Data`; a delivery failure raises `EAutomationClientError`, its ancestor.
- **A modal's text:** `GetProp( 'active', 'Message', 'Caption' )` reads a `ShowMessage` / `MessageDlg` text, which `dialogs` cannot (the VCL builds it from a `TLabel`, which has no window).
- **`TAutomationDiscovery`**: the transport and trust checks (`ReadEndpoints`, `PidOwnsLocalPort`, `PidIsSameUser`, `IsPidAlive`, `Send`), shared with GITLAKMCP's `app_*` tools. `ReadEndpoints` takes a trust check (default: the same user) and sweeps files of exited processes.  `PidOwnsLocalPort` honours a discovery file only when the advertised PID listens on `127.0.0.1:port` and nothing else could take a connection to it: it reads the IPv4 AND IPv6 TCP tables ( `ListenersOnPort` ), counts a row as a listener when its state is `LISTEN` or 0 with no remote end ( `RowIsListener`: since the Windows updates of 2026-11-05 on build 26300 every new listener reports state 0 ), and treats an IPv6 listener on `::`, `::ffff:127.0.0.1` or `::ffff:0.0.0.0` as one on the wildcard address ( `Ipv6ListenerReachesLoopback` ); the decision itself is `ListenersTrust`.  A table that cannot be read is untrusted, except an absent IPv6 stack.
- **Run it through `test_run` on the hidden desktop, not directly in a session someone is typing in**: each launched app's window takes the keyboard focus (found 2026-10-31; launching it not-activated hung the suite instead).
- **Never call it from the driven app's main thread**: the commands run there, so the reply would wait for itself.
- **Register a GUI suite in GITLAKMCP's `[TestRunner] DesktopTargets`.** On the service's own window station no window is visible: modal dialogs are never listed and screenshots come out blank (measured 2026-10-31). A suite that needs a database or a long set-up also belongs in `OnRequestTargets`, so `verify_change` leaves it to be run when asked.

---

## Agent side — `gitlak-mcp` `app_*` tools

| Tool | cmd |
|---|---|
| `app_list` | scans the discovery dir → running instances |
| `app_ping` | `ping`/`info` |
| `app_tree` | `tree` |
| `app_get` / `app_set` | `get` / `set` |
| `app_click` | `click` |
| `app_click_at` | `click_at` |
| `app_control_at` | `control_at` |
| `app_drop_files` | `drop_files` |
| `app_action` | `action` |
| `app_keys` | `keys` |
| `app_dialogs` | `dialogs` (list / answer) |
| `app_field_get` / `app_field_set` | `field_get` / `field_set` |
| `app_dataset` / `app_dataset_op` | `dataset` / `dataset_op` |
| `app_screenshot` | `screenshot` (returns a Desktop PNG path to `Read`) |
| `app_command` | any command, including registered ones (`tree_text`, `ide_*`, `debug_*` in the IDE) and `tree` with `deep` |
| `app_query` | any command that only reads, sent with `readOnly:true` (so `check` and `commands` too); refused by the tool unless the server is 0.17 or later, since an older one ignores `readOnly` |

`target` accepts an app name or PID, or is omitted when only one instance is running. They are GITLAKMCP's `app_*` tools (a private repository).

---

## API

```pascal
TAutomationServer = class
  class procedure Start( const AAppName: string; ADisableIdleTimers: Boolean = True );
  class procedure Stop;                             // stop + delete discovery file
  class function  IsRunning: Boolean;
  class function  Port: Word;
  class function  ActiveConnections: Integer;       // connections not yet released (0 when stopped);
                                                    // a test waits for its prior count so late frees are not a leak
  // commands from outside this unit
  class procedure RegisterCommand( const AName: string; const AHandler: TAutomationCommand;
    AThread: TAutomationCommandThread = actMainThread; AAccess: TAutomationCommandAccess = acaAct );
  class function  IsReadOnlyRequest( ARequest: TJSONObject ): Boolean;   // 0.17: the request carries readOnly:true
  class procedure UnregisterCommand( const AName: string );
  // addressing, exactly as the built-ins do it - for a registered command's handler
  class function  ResolveForm( ARequest: TJSONObject ): TForm;
  class function  ResolveComponent( ARequest: TJSONObject; AForm: TForm ): TComponent;
end;

TAutomationCommand       = reference to function( ARequest: TJSONObject ): TJSONValue;
TAutomationCommandThread = ( actMainThread, actWorkerThread );
TAutomationCommandAccess = ( acaAct, acaRead );        // 0.17: acaRead runs under readOnly
EAutoError               = class( Exception )   // CreateCode( Code, Msg ) / CreateCodeData( Code, Msg, Data )
```

## Registered commands

A host can add commands of its own without touching this unit:

```pascal
TAutomationServer.RegisterCommand( 'myapp_state',
  function( ARequest: TJSONObject ): TJSONValue
  begin
    Result := TJSONObject.Create.AddPair( 'jobs', TJSONNumber.Create( JobCount ) );
  end );
```

- **Built-in commands are matched first**, so a registered name can never shadow one.
- Names are matched without regard to case. A name already registered is **refused** (`EArgumentException`, since 0.13): replacing it let a second package take the name over silently, and the first package's `UnregisterCommand` then removed the second's command. Unregister first to replace one.
- The handler returns the `result` value, and the server owns it. To fail, **raise `EAutoError`**: its `Code`, message and optional `Data` come back as `error`. Any other exception is `Internal`.
- Register before `Start`, or at any time after: the registry is guarded.
- **Say whether it only reads** (0.17): pass `acaRead` after the thread, and it runs under `readOnly` too.  Left out, it is `acaAct`, the safe default, and `readOnly` refuses it.  A handler registered `acaRead` that an argument can make act (an evaluation allowed to run code, say) checks `IsReadOnlyRequest` and raises `EAutoError` with the code `NotReadOnly`.
- Address forms and components with `ResolveForm` / `ResolveComponent`, so a registered command understands paths, synthetic names and `Ambiguous` exactly as the built-ins do.
- gllIdeAutomation registers 39 commands this way: `tree_text` and the ToolsAPI set (`ide_quit`, `ide_menu_click`, `ide_designer_show`, `debug_step`, ...).
- `RenderControl( resolve, maxWidth, fileStem )` (0.13) renders whatever control `resolve` returns exactly as `screenshot` renders a named one, for a target the built-in addressing cannot name. Call it from an `actWorkerThread` handler: it synchronises `resolve` onto the main thread and renders on the calling one (gllIdeAutomation's `ide_designer_screenshot` does this).

## Tests

`Tests\gllAutomationServerTests.dproj` — 98 DUnitX tests ( 2026-11-07 ). `TestGllAutomationClient` (25) drives a second copy of the test exe, started with `/CLIENTTARGET` as a small target app: launch, the commands, error codes, a raising handler, a modal dialog read and answered, screenshots to a path, `close`, `Attach`, an app that exits early or never advertises, the trust checks on planted discovery files, and the TCP-table rules on synthetic rows ( `RowIsListener`, `Ipv6ListenerReachesLoopback`, `ListenersOnPort`, 2026-11-07 ); five hand mutations ( the `HandlerRaised` check, the port-ownership check, `close`'s `MainForm.Close`, the absolute-path rule, an IPv6 listener's wildcard address ) each turned its own test red.  The rest predate it: 33 end-to-end over loopback, plus 16 of gllIdeAutomation's pure rules (`TestGllIdeAutomationRules`, compiling `..\gllIdeAutomation\src\gllIdeAutomation.Rules.pas` from source). The end-to-end ones cover the command registry, the envelope contract, addressing (paths, `Ambiguous`, docked and synthetic names), property paths, `keys`, and screenshot render mode (an off-screen control's own colour, a cropped `TLabel`, a whole form with its children, `maxWidth`). The four screenshot tests ignore themselves in Session 0, so through GITLAKMCP's `test_run` (a service) expect 18 passed / 4 ignored; run the exe from a desktop session for 22. The test project links this package's DCUs from `..\37.0\<Platform>\<Config>`, so **build the package first**. Mutation-proved on 2026-10-13: dropping the Shift state from typed text and resolving an ambiguous name to its first match each turned exactly one test red; rendering into a 24-bit bitmap turned the three pixel-checking screenshot tests red.

## Related

- GITLAKMCP's `app_*` tools (a private repository) — the agent-side client.
- `gllAutomationServer.Client.pas` — the test-side client and the shared transport.
- `gllIdeAutomation\` in this repository — the IDE host and its registered commands.
