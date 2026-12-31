# Desktop Bar

A floating taskbar for Windows 10 and 11, written in Rust. Each monitor starts with a centered bar without a drop shadow. You can customize its layout independently. Pin apps, switch windows and open quick settings. Select the middle pill for music, timers, Stash and to-dos. Click the date and time for the calendar and notification history.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/bar-light.png">
  <img src="docs/bar-dark.png" alt="Centered Desktop Bar with system readings, clock, Home and pinned apps" width="100%">
</picture>

## About this copy

This is a modified copy of [k1ri2o/smooth-v2](https://github.com/k1ri2o/smooth-v2) 0.11.10. It changes the **AI limits** panel:

- Each account shows how old its numbers are once they are a minute old, for example **Last seen 19m ago**. The original waits for half an hour.
- When Claude is listed, a **Refresh** button beside the gear opens [Claude's usage page](https://claude.ai/settings/usage) in your browser, where the numbers are live.

These changes were written with [Claude](https://claude.ai), Anthropic's AI assistant.

Updates still come from the original project. Installing one replaces this copy and removes these changes. To keep them, turn off **Settings → Privacy → Automatic updates**.

## Updating a running copy

From 0.11.2 onward, use **Settings → About → Update & restart** when a download is ready. Older versions can upgrade once using the [latest release](https://github.com/k1ri2o/smooth-v2/releases/latest).

Pin any clipboard items you want to keep before restarting. Open a newer `desktop-bar.exe` on the default profile. The prompt shows both versions. Choose **Yes** to install for this Windows account and restart. **No** leaves a running copy alone. If the installed bar is closed, **No** runs the downloaded copy once and **Cancel** exits.

Check **Settings → About** to compare the running and installed versions, see which copy starts at sign-in and receives updates, and check the resolution, scale and edge reservation for each active display. These details stay on your PC.

## Try it first

From the folder containing `desktop-bar.exe`, run this command in PowerShell.

```powershell
.\desktop-bar.exe --try
```

Trial mode leaves the Windows taskbar and keyboard shortcuts in place and skips all update checks. Quit the trial before starting a normal session. Close any other taskbar replacement first.

| Command | Effect |
| --- | --- |
| `.\desktop-bar.exe` | Start the bar or open settings if it is already running. By default, a normal session replaces the Windows taskbar, Start and Alt+Tab. |
| `.\desktop-bar.exe --quit` | Exit and return control to Windows. |
| `.\desktop-bar.exe --restore` | Restore the Windows taskbar from its recovery file after an interrupted exit. |
| `.\desktop-bar.exe --install` | Install for the current user, create a Start shortcut and launch the installed copy. |
| `.\desktop-bar.exe --uninstall` | Remove the installed copy. A separate prompt asks whether to delete local data. |

Click an app to bring it forward. Clicking its icon again cycles its windows, or minimizes it if it has only one. Hover to pick a specific window. Tap **Alt+Tab** to switch immediately or hold Alt to see the picker. Under **Settings → Bar**, choose the screen edge, which apps to show on each screen and when the bar hides.

### Startup and Task Manager

**Start with Windows** uses a visible sign-in task for your Windows account. It runs with normal permissions, including on battery power, with no added delay. The task appears in Task Scheduler under **Desktop Bar - Sign-in**. Turn off **Start with Windows** in the bar's settings to remove it. If Windows blocks task registration, the bar uses the standard startup list.

Installing this version migrates an enabled startup entry. If you updated the executable in place, switching **Start with Windows** off and back on selects the new method. The bar can appear while Explorer starts and takes over the Windows taskbar once it is ready.

Each settings folder runs one bar. Opening the shortcut again brings up settings. In a normal session, Task Manager also shows **Desktop Bar Recovery** (`desktop-bar-recovery.exe`). This small local helper waits for the bar to exit so Windows can get its taskbar back after a crash. The main executable includes the helper and verifies its contents before starting it.

### Windows key in administrator games and apps

If tapping the Windows key in an administrator app opens Windows Start, enable **Settings → Shortcuts → Windows key**. Under **Administrator games and apps**, choose how long you want the helper to run.

- **Start with Desktop Bar → Set up** is available on installed copies. Approve the setup once with the same Windows administrator account. It installs the helper in Program Files and adds a visible, on-demand task named **Desktop Bar - Windows Key** followed by your Windows account ID. It starts when Desktop Bar needs it and survives normal updates. Use **Remove** to withdraw approval.
- **This session → Enable** asks Windows for approval each time you enable the helper. This option works on portable copies too. **Turn off** pauses the helper for the current session.

Quitting the bar or turning off **Windows key** stops the helper. Only the helper (`desktop-bar-win-key.exe`) runs elevated during normal use. Desktop Bar and its launcher keep their usual permissions. The helper sends only a Start request, leaves combinations to Windows and saves no keystrokes. Windows security screens, other accounts and games that block shortcuts may still use Windows Start or ignore the key. If the approved task is removed or needs repair, return to **Shortcuts** to set it up again.

### Layout and apps

Choose **Settings → General → Size → Veyqn** to match the height of the small Windows 10 taskbar. At 100% scaling it uses 30 pixels, compared with 51 for Small. Default app icons are 16 pixels wide, spaced 37 pixels center to center. To reserve that space, turn on **Replace the taskbar**, set **Hide by itself** to **Never** and enable **Keep space for the bar**. If Windows already moved desktop shortcuts, you may need to move them back once.

New profiles use a top bar, floating panels, Normal size, dark live glass and relaxed spring motion. Existing settings carry over. To match another PC, open **Settings → Bar → Bar preset**.

- **Standard** restores the default appearance and panel behavior. Change the edge back to Bottom if you prefer.
- **Export** and **Import** share a local JSON file with the edge, sizing, auto-hide, reserved space, app icon options, panel behavior, colors and motion. Pins, personal data, monitor assignments, shortcuts and permissions stay on the original PC.
- **Undo** restores the prior appearance during the current session. Windows animation and transparency preferences still apply.

Right-click the bar and choose **Edit layout**. Drag Apps or another widget between Left, Center and Right. Choose Custom, Minimal, Productivity or macOS. Change spacing, choose a widget size, join compatible neighbors or hide widgets. **Auto-collapse** shrinks widgets when space is tight. **Lock layout** prevents accidental dragging. Use the display selector for a separate arrangement on each monitor. Export and import here share just one widget layout in a separate local JSON file.

Scroll over Apps to reach more icons or search the overflow. Right-click a pin to start a folder. **Settings → Bar** offers compact icons and a review of Windows taskbar pins you can add. Start also finds local desktop and Start menu shortcuts, Epic installations and supported game links.

### Recycle Bin

Click the bin for recent items, restore an item or open the full Windows Recycle Bin. Drag local files or folders toward the bin. When the lid lifts, release on the bin or the **Drop to recycle** target to review a request to recycle them. Cancel to keep the originals. Emptying the bin uses the Windows confirmation dialog.

### Device batteries

Turn on **Settings → Bar → Islands → Device batteries**, or drag it from **Hidden** in **Edit layout**. It starts off. Each number on the bar is a battery percentage. The icon identifies the device type. Hover to see names, or open the panel for charging status and a refresh button.

- Choose **1–5** under **Show lowest**. The bar starts with the two lowest live levels.
- Click **+** to add a specific device or **✓** to remove one. Your first change keeps the remaining devices in order. New choices go last. At five, remove one to make room. Use **Automatic** to go back to the lowest levels.
- Your selections stay on this PC. A missing device keeps its slot and shows a dash until it reconnects. A real 0% still shows as zero. The row resizes after you close the panel.

Windows supplies levels for supported Bluetooth accessories and game controllers. For compatible USB receivers, earbuds and other devices, run [BatteryHub](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor) separately. Desktop Bar reads its [local status file](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/docs/yasb.md) when fresh. It never installs or launches BatteryHub. Device names and readings stay in memory. Manual selections use local lookup values derived from the device names. Devices reporting the same name share one slot. Removing the widget from all active bars stops its background checks.

### Panel behavior

**Settings → Bar → Floating panels** works the same way on Windows 10 and 11. Turn it on to open panels separately and keep the row still. Turn it off to expand panels in the bar. **Win+V** opens at the music island and the calendar opens at the clock.

With floating panels off, Start unfolds directly from the app strip. The icons stay clickable in the same positions above the menu on a top bar or below it on a bottom bar. Short strips widen into a readable grid. Long strips extend the menu from the end with the Start button. Opening Start leaves the rest of the row and the **More apps** list in place. Fewer pins leave more room for All apps.

When a panel needs more room, the bar temporarily moves app icons closer together. Extra apps stay available under **More apps**. If the row is still too narrow, the panel unfolds from the bar toward the desktop. Closing it restores the usual spacing and scroll position. A shortcut for a hidden button opens from the middle of that display's row.

The layout stays put while a panel is open, even when the song title changes. Sound, Wi-Fi and other Quick settings pages stay anchored to the original button. Turning off animation effects in Windows makes panels appear immediately.

**Settings → Bar → Close panels when the pointer leaves** is off by default. Turn it on to dismiss a panel half a second after leaving. Move back to the panel or its button to cancel. Near an edge or in the gap you have up to 1.2 seconds. Keyboard shortcuts and typing keep the panel open until the pointer visits it again. Dragging, editing, submenus and the Settings window are protected.

### Quick settings and notifications

Click the date and time for the current month. Select the month heading to switch to a single week. Select a day to view or add local events. Switch between **Calendar** and **Notifications** without changing your Stash or to-do selection on the music side.

Click the network or volume icons. The microphone tile toggles mute. Its arrow opens input device and volume controls. Power settings are available from the gauge in the footer. The keyboard indicator shows the active input language. Use **Win + Space** to change it.

In **Settings → Notifications**, enable **Notifications** to show **Notification history** in Quick settings. You can also click the clock and select **Notifications**, or press **Win + N** with Windows key integration on. The Connected status means the Windows listener has successfully read the list. This is the current Windows history. Dismissing or clearing entries here also removes them from Windows.

**App badges** puts a red number on the top-right corner of an app icon. A red dot means the app requested attention without reporting a total. Hover for the full count when the badge reads **99+** or the icon is too small for a number. Folders and More apps combine counts for their contents. Turn badges off in **Settings → Notifications → App badges**.

Desktop Bar uses explicit unread totals from supported messaging apps’ window titles and tray tips. When no total is available and **Notifications** or **Show in the pill** is enabled, it counts new Windows notifications received this session. Visiting the app clears that local count and leaves Windows history intact. Dismissing a notification also removes it from the count. Older history, muted senders and repeated flashes do not add to it. The notification count can differ from the number of unread messages. Apps that expose only a private overlay may show no badge. Badges use existing local signals and do not request notification access or save message content.

To keep ordinary app pop-ups on the bar, enable **Show in the pill** and **Pop-ups only on Desktop Bar**. Leave Windows notifications enabled. Desktop Bar temporarily switches off eligible senders’ Windows banners and restores their previous preferences when you turn the option off, lose notification access or quit. Windows keeps history. System alerts, priority senders, a newly registered sender’s first alert and pop-ups drawn directly by other apps may still appear. Trial mode leaves Windows banner preferences alone.

### Downloads

Click the down arrow above the outlined tray next to your apps. Drag a file or folder from the menu to another app to offer a copy. The original stays in Downloads. Click a document or media file to open it. Click the folder icon beside an item to select it in Explorer. Installers, scripts, shortcuts and unknown types are selected in Explorer when clicked.

The menu shows the 100 most recent matches. Typing searches filenames throughout the top level of your Windows Downloads folder. Use **Open Downloads folder** for the complete list. The menu refreshes while open and skips partial, hidden and online-only items. It reads directory metadata locally, draws file badges from extensions and keeps no download history. Clipboard history can stay off.

Drag the circle along the bar to move it. To hide it, turn off **Edit layout**, then choose **Downloads**.

### Fullscreen apps

On Windows 10 and 11, move a visible pointer to the very top of a fullscreen display and pause for about a third of a second. If your bar is at the bottom, use the bottom edge. Click **Show bar** to use the bar over the game or video. Move back into the app to dismiss it. A quick pass won't open the bar. Turn this off in **Settings → General → Fullscreen reveal button**.

The button needs a visible pointer and a game that lets Windows show overlays. Games that hide the pointer or use exclusive fullscreen may require switching to a windowed or borderless mode.

With **Show in the pill** enabled, an incoming notification in a recognized fullscreen game appears by itself at the top center, including when the bar uses the bottom edge. It fades after your usual notification duration and never intercepts a click. Desktop Bar respects its Do Not Disturb mode, active focus timers and muted senders. It skips recognized verification codes. Other notifications can contain personal text, so turn on Do Not Disturb when streaming or sharing a screen.

When enabled in **Edit layout**, **Show desktop** keeps its place even with long app lists. On Windows 10, if the same fullscreen game still covers the desktop after a click, Desktop Bar asks that game to minimize once. Use its app icon or Alt+Tab to return.

Desktop Bar hides for fullscreen games and videos. On Windows 11, it keeps the existing work area when a game already fills the display. If the game opens displaced or needs more room, the bar releases that edge. The bar returns when you switch back to a normal window. On Windows 11, switching away from a borderless fullscreen game leaves the game at the monitor origin behind the new window. Other displays keep their own bars. You can open Settings on the free display while a game is running. A game dialog or a change of focus on another screen leaves the fullscreen display clear. Regular maximized windows still respect **Keep space for the bar**.

With **Keep space for the bar** enabled and auto-hide off, Desktop Bar checks the reserved area before launching an app. On Windows 10 and 11 it rechecks the first exposed maximized app on each display after a late maximize, an Alt+Tab switch or a change to the work area. On Windows 11, it also checks maximized apps above a background fullscreen game when a smaller window has focus. This keeps custom title bars in Discord and Slack accessible even with a fullscreen game behind them. On affected Windows 11 Chromium windows such as Slack, Desktop Bar temporarily switches off the Windows backdrop and frame drawing while maximized against the bar over a fullscreen app without a Windows work-area reservation. This clears a gray strip in the gap above the title bar. Restored windows and windows you are dragging keep their positions. Apps can still briefly draw a splash screen or set their own initial bounds.

### Profiles and window previews

Windows that share a launcher can have separate bar buttons. Desktop Bar uses the app ID, shortcut and window icon that Windows supplies. Chrome profiles can stay separate even when they share a process. Windows with the same identity and artwork normally share a button. Floating browser previews get their own group. When multiple groups share a process, use **Close** or **Close all windows** to close only the chosen group.

Alt+Tab follows recent foreground use. A window stays available even if it floats above other apps. The switcher remembers only open windows and keeps that order in memory. Windows can withhold a live preview, in which case the card may display an icon or a blank image.

**Quick settings → Screenshot** opens the Windows snipping overlay. Win+Shift+S and Print Screen keep their Windows behavior. The bar holds its position while you select a region and while Windows restores focus. When Desktop Bar is at the top, it asks Windows to move a separately movable toolbar to the bottom. If Windows combines the toolbar with the capture surface, the controls stay at the top. A bottom bar leaves Windows placement unchanged.

## Music

Music controls and the live spectrum are on by default for new configurations. The bar reads playback information from Windows. While the spectrum is visible and music is playing, WASAPI loopback analyzes the selected output device's mix in memory. Other sounds playing on that device can move the seven bars too. The analyzer never opens a microphone, saves audio or sends it anywhere.

Under **Settings → Home panel**, turn off **Music spectrum** to keep playback controls without the analyzer. Turn off **Music** to disable both. Existing music preferences carry over.

## Privacy

Desktop Bar needs no account and has no analytics. It reads Windows information locally to display apps, tray icons, system load and microphone or camera activity indicators. Only the updater contacts the internet. For offline use, turn off **Settings → Privacy → Automatic updates** and skip manual checks.

### Clipboard and screenshots

Clipboard history starts off. Turn on **Remember what I copy** during setup or under **Settings → Clipboard** to start a searchable history of new copies. This also enables **Stash** in Home and **Screenshots** in the center pill. You can adjust these independently, including how long the preview stays visible. Disabling the preview still lets history keep copied images.

When history accepts a text copy, the pill briefly shows a check and **Text copied** without displaying the contents, even with auto-hide on. A narrow pill shows just the check. Fullscreen displays, Do Not Disturb, focus sessions and higher-priority previews suppress this feedback. A free display can still show it. Turn it off under **Settings → Clipboard → Text copy confirmation**.

1. Take a screenshot with **Win+Shift+S** or **Print Screen** and let Windows copy it to the clipboard.
2. Drag the thumbnail from the pill into an app that accepts files. Open the preview to copy, draw on, pin or delete the image.
3. Press **Win+V** to find an earlier copy. **Enter** pastes it, **Ctrl+Enter** copies it, **Ctrl+P** pins or unpins it, and **Delete** removes it. Turn off **Win+V** in Clipboard settings to leave the shortcut to Windows.

**Only pins survive a restart.** Unpinned entries stay in memory until you quit or they expire. Under **Settings → Clipboard → History limits**, choose 1 hour to 7 days, 10–300 text or file entries and 5–120 pictures. Defaults are three days, 150 entries and 60 pictures. A lower limit that would discard an existing item takes effect at restart. Older entries may be discarded sooner to limit memory use. **Clear everything** leaves pins in place. Delete a pin individually to remove it. Copied files are references to local paths, so deleting an entry leaves the original file alone.

Pinned history and its images are encrypted with Windows Data Protection (DPAPI) for your Windows account. Dragging, opening, editing or revealing an image creates a temporary, unencrypted PNG for other apps to use. Desktop Bar tries to remove exports after 15 minutes, when you clear the corresponding entries, or when you quit. An interrupted exit or an open file can delay cleanup. Apps you share an image with can keep their own copies.

**Password detection can miss secrets.** Desktop Bar skips private clipboard formats, copies from known password managers, likely credentials and active login codes. It does not inspect images for sensitive text. Disable history before copying anything you cannot risk keeping. Windows clipboard history, cloud sync and Snipping Tool's own saved screenshots are managed separately by Windows.

For a new Wi-Fi connection, Desktop Bar uses a temporary Windows profile and clears the password field when you submit or dismiss it. After a successful connection, it asks Windows to save the profile for your account. Desktop Bar keeps no Wi-Fi password database.

### Updates

Choose **Settings → About → Check for updates** to check now. You can also check in **Settings → Privacy**. When a download is ready, **Update & restart** replaces the check button. Pin clipboard items you want to keep, then click once. Desktop Bar saves settings and restarts itself. A normal quit or changing the automatic download preference discards the pending download.

Automatic downloads are on by default. Desktop Bar checks [this fork's latest stable release](https://github.com/k1ri2o/smooth-v2/releases/latest) about 15 seconds after launch and every four hours while up to date. A failed check retries after 15 minutes. Only publishing a stable `vX.Y.Z` release with a `desktop-bar.exe` asset offers an update to installed copies. Desktop Bar checks the file size and SHA-256 digest against GitHub's release metadata and verifies the executable's product name and version. The previous file is kept until the replacement starts successfully. If the replacement fails to launch, the bar attempts to restore the original and lets you retry.

GitHub receives a normal HTTPS request including your IP address. Desktop Bar sends no clipboard contents, search terms, settings or usage history. Links on the **About** page open the fork in your browser only when selected.

### Other optional features

These features start **off**. Open **Settings → Privacy** for the main switches and links to related settings.

| Setting | What it accesses |
| --- | --- |
| Notifications | Separate switches display Windows history at the clock, show new alerts in the pill, or find login codes locally. Each needs notification access. History enables Win+N when Windows key integration is active. |
| Screen time | Turn it on under **Privacy** to add the widget and save daily foreground time on this PC. Recording pauses when no active bar includes the widget. Upgrading from 0.10 requires a fresh opt-in. Existing local history is preserved. |
| Start and search | Separate switches show recent files from Windows and search the local Windows index. |
| AI limits | Reads selected local sources such as Codex session files, T3 Code caches, the Claude app or a JSON file. |
| Notifications → Agents | Reads local T3 Code thread titles and status so you can open threads that need attention. |

Login code suggestions are temporary. When you copy a suggested code, Desktop Bar places it on the Windows clipboard with flags requesting exclusion from history and cloud sync.

The AI limits panel reads saved numbers, so they can be older than the ones Claude shows. The Claude app writes its file only now and then. Opening the panel reads the file again. **Refresh** opens Claude's usage page in your browser and does not change the numbers on the bar. Desktop Bar never uses your Claude sign-in.

Selecting **AI limits → Claude Code** replaces the Claude Code status line with a local Desktop Bar command. The command saves usage percentages and reset times for the five-hour and seven-day windows. Disconnecting or uninstalling restores the previous status line if the Desktop Bar command is still in place.

### Local storage

**Settings → Privacy → Open folder** opens `%LOCALAPPDATA%\DesktopBar`. Set `DESKTOP_BAR_HOME` to use a separate folder. Other than pinned clipboard data, treat the files here as plain text. Keep the folder private.

| Files | Contents |
| --- | --- |
| `config.toml`, `todos.json`, `events.json` | Preferences, pinned apps, to-dos and local calendar entries |
| `taskbar.txt`, `timer.json` | Temporary taskbar and timer recovery state |
| `pending-update.txt` | Version number of an approved update, used to flag an interrupted installation |
| `Recovery/` | Verified local copy of the taskbar recovery helper |
| `stash.dat`, `stash/` | Encrypted clipboard pins and pinned images |
| `stash-exports/` | Temporary PNGs for opening, editing, revealing or dragging images |
| `screen.json` | Optional daily per-app time |
| `claude-statusline.json`, `claude.json` | Claude Code status-line backup and usage limits |

When history first opens after an upgrade from 0.8, Desktop Bar migrates eligible pins from `stash.json`, discards unpinned entries and removes the old index after a successful migration. Turning off history clears the current session and stops new entries. Remove saved pins individually before turning it off if you want to discard them. The uninstaller offers to remove local data.

## Build from source

Use the stable Rust MSVC toolchain, Visual Studio C++ Build Tools and the Windows SDK. From the repository root, run

```powershell
$env:CARGO_ENCODED_RUSTFLAGS = "--remap-path-prefix=$env:USERPROFILE=/build"
cargo build --release --locked -p desktop-bar-shell
.\target\release\desktop-bar.exe --try
```

See the [changes](CHANGELOG.md), [design notes](docs/DESIGN.md) and [development checks](CONTRIBUTING.md).

## License

Desktop Bar is distributed under [GNU GPL version 3](LICENSE). See [credits and component licenses](NOTICE.md) for the source of this fork and the licenses of the reusable crates.
