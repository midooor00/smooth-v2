# Changes

## Unreleased

Modified on 2026-12-31 from version 0.11.10.

- The AI limits panel shows how old the numbers of an account are after one minute instead of 30.
- Added a **Refresh** button to the AI limits panel when Claude is listed. It opens Claude's usage page in the browser, where the numbers are live. The bar still reads only saved numbers and never signs in.

## 0.11.10

Modified on 2026-12-30 from version 0.11.9.

- Minimize toward the app’s button on a top or bottom bar, including when you click the window’s own minimize button. Restore follows the reverse path.
- Grouped apps use their folder. Apps outside the visible strip use **More apps**. The destination follows the layout and scaling of each display.
- Windows still controls animation speed and reduced motion. The original Windows taskbar keeps its own animations when Desktop Bar is running alongside it.

## 0.11.9

Modified on 2026-12-29 from version 0.11.8.

- **Floating panels** now controls how panels open on both Windows 10 and 11, even when the bar is full. Turn it on to keep panels separate.
- With floating off, the bar first narrows the gaps between app icons. Extra apps remain available in **More apps**. Closing the panel restores the usual spacing and scroll position on that display.
- When the row is too narrow, panels unfold from the bar toward the desktop. This works at either screen edge and respects reduced motion.

## 0.11.8

Modified on 2026-12-28 from version 0.11.7.

- Kept the menus and window controls of the maximized Steam desktop client clear of Desktop Bar on Windows 11, including when you switch away from a fullscreen game or put a smaller window in front of Steam.
- Preserved Steam's bottom gap when switching the bar between the top and bottom. Quitting normally with a fullscreen game open gives the space back to Steam.
- The change checks Steam's desktop window specifically. Games, fullscreen views and ordinary popups keep their existing behavior.

## 0.11.7

Modified on 2026-12-28 from version 0.11.6.

- Fixed a Windows 11 issue where quitting Desktop Bar with a fullscreen game still open could leave a maximized Discord or Chromium window partly off-screen. The bar checks the work area Windows restores and clears a leftover offset on matching windows without changing focus.
- The correction runs only during a normal exit. It skips games and any window that you moved, resized or that already fits the new work area.
- The one-time Windows key setup from 0.11.6 carries over automatically.

## 0.11.6

Modified on 2026-12-28 from version 0.11.5.

- Fixed the gray strip that could appear below the bar when a maximized Discord window lost focus. The fix leaves the window in place and restores its frame when it regains focus.
- Kept buttons clickable while the first panel opens from a bottom bar. The input area now moves with the panel, including on crowded layouts.
- Installed copies now offer **Settings → Shortcuts → Start with Desktop Bar → Set up**. Approve once with your Windows account to start the Windows key helper automatically for administrator games and apps. Only the helper runs elevated during normal use.
- You can still enable it for one session, pause it, or remove the automatic setup. Normal bar updates keep the approved helper. Users who leave it off get no new startup task or approval prompts.

## 0.11.5

Modified on 2026-12-28 from version 0.11.4.

- **Device batteries** now pairs each live percentage with a device icon and a small charge meter. Hover to see the device names.
- Pick **1–5** to show the lowest live levels automatically, or use **+** and **✓** to choose devices in your own order. The default is two. Disconnected pins keep their place with a dash.
- For a game or app running as administrator, open **Settings → Shortcuts → Administrator games and apps → Enable**. Approve **Desktop Bar Windows Key** with the same Windows account. The helper handles a single Windows key tap while Desktop Bar keeps its normal permissions.
- The helper is optional and stops when you turn it off or exit Desktop Bar. It has no sign-in entry. Other Windows key combinations stay with Windows in administrator apps.

## 0.11.4

Modified on 2026-12-28 from version 0.11.3.

- Switching between Music, Start, Device batteries and other bar panels now closes the previous panel as the next one opens. The previous menu's text and buttons disappear immediately.
- Start stays attached to the app strip as neighbouring widgets move. Reopening it during a close reverses the animation.
- Floating panels and grouped widgets use the same reveal on top and bottom bars. Reduced motion still turns these transitions off.
- On a bottom bar, switching between short and tall menus keeps the buttons easier to click during the transition.

## 0.11.3

Modified on 2026-12-28 from version 0.11.2.

- With **Floating panels** off on Windows 11, Start unfolds directly from the app strip. The icons remain clickable and no other widgets move. This works on top and bottom bars, including crowded layouts.
- Typing in Start or clearing the search field keeps the menu the same size and in the same position, including with **Floating panels** on.
- Desktop Bar now listens for Windows Start appearing during a fullscreen focus change. If Windows opens Start, Desktop Bar immediately removes its own Start menu, even mid-animation.
- After a restart with a game in the background, Desktop Bar can correct a maximized app shifted off-screen by one bar height before you switch back to it.

## 0.11.2

Modified on 2026-12-28 from version 0.11.1.

- **Update & restart** applies a verified download when you click. The bar saves your settings, starts the replacement and retires its old executable after startup. An ordinary quit leaves the installed version alone. Pin clipboard entries you want to keep before restarting.
- The Windows key now uses the same Start handling on Windows 10 and 11, including while switching into or out of fullscreen. If Windows opens its own Start menu, Desktop Bar yields to it.
- Start opens from the app grid with a taller, stable layout. On Windows 11 with **Floating panels** off, it narrows first and temporarily makes room beside the apps when necessary. Your saved layout and pins stay intact.
- **Edit layout → Hidden → Device batteries** adds an optional panel for connected Bluetooth accessories, supported controllers and [BatteryHub](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor) readings. The bar shows the lowest current percentage and keeps last-known values in the panel.

## 0.11.1

Modified on 2026-12-28 from version 0.11.0.

- With **Floating panels** off on Windows 11, Disks and the other widgets expand in the bar like Music. Start opens at the app grid, Win+V at the music island and the calendar at the clock.
- Grouped widgets and the app dock keep their buttons. If a panel cannot fit, it opens below a top bar or above a bottom bar. Windows 10 keeps its separate panels.
- **Settings → Bar → Close panels when the pointer leaves** is optional and off by default. Return within half a second to keep a panel open. Small misses get extra time. Keyboard navigation, text entry, drags and submenus pause automatic closing.

## 0.11.0

Modified on 2026-12-28 from version 0.10.14.

- Open **Settings → Bar → Bar preset** to match Desktop Bar across PCs. **Standard** sets a top bar, floating panels, Normal size, dark live glass and relaxed spring motion. **Export** and **Import** share appearance and behavior separately from widget layouts. **Undo** restores the previous appearance during this session. Upgrading keeps existing appearance choices.
- Start, Clipboard and the clock stay clear of the bar. Open menus keep their position during track changes and app or tray updates. Switching displays removes the old panel immediately. Short screens get scrolling controls and pages of window previews.
- When Desktop Bar starts over a fullscreen app, it checks coverage before showing its windows. Switching apps keeps the game behind desktop windows. Desktop Bar rechecks exposed maximized title bars on each monitor and cancels stale corrections after a focus or placement change.
- Win+V, Win+N and text copy confirmations can use a free display while a game occupies the other. Text copy confirmation also works with auto-hide.
- **Privacy change** — If you use Screen time, turn it on again in **Settings → Privacy**. Existing history stays local. An imported layout or disconnected monitor cannot start recording.
- **Settings → About** shows the running and installed versions, sign-in and update targets, display scaling and reserved space. A newer download offers to upgrade a closed installation too. Interrupted updates are reported on the next launch.

Pin any clipboard items you want to keep before restarting. Unpinned history clears on exit.

## 0.10.14

Modified on 2026-12-28 from version 0.10.13.

- Click the date and time to open the month calendar with local events and an optional Notifications tab. Win+N opens notification history directly when enabled.
- The music island keeps playback, timers, Stash and to-dos. Changing tabs at the clock leaves your Home tab alone.
- With clipboard history enabled, copying eligible text briefly shows a check and “Text copied” in the island. Compact layouts use a check. Turn this off under Settings → Clipboard → Text copy confirmation.

## 0.10.13

Modified on 2026-12-28 from version 0.10.12.

- Win+V opens Clipboard above a bottom bar or below a top bar. The music island and app buttons stay in place, even with Floating panels off.
- On Windows 11, keep maximized Chromium windows with custom title bars clear of the bar when switching away from a fullscreen game. Cover the exposed desktop strip so background menus and resize borders stay hidden.
- Finish closing an expanded menu before showing the first frame of Start or Clipboard, even when you reopen immediately.
- Keep maximized desktop windows aligned when changing the bar's size or edge while a fullscreen game is running.

## 0.10.12

Modified on 2026-12-28 from version 0.10.11.

- Open each bar menu at its own button and immediately detach the previous menu, even on a fast close and reopen. Keep the Quick settings reveal and the music animation.
- Restore the row before Start opens from an expanded panel. Test rapid menu switches with music playing on both Windows layout paths.
- When you open a newer download while an older copy is running, Desktop Bar shows both versions and offers to install and restart. Settings and pinned clipboard items carry over.

## 0.10.11

Modified on 2026-12-28 from version 0.10.10.

- Start now opens separately at its own button on Windows 10 and 11, even with floating panels disabled. Clicking Start and pressing the Windows key use the same anchor.
- Switching between Start and another menu opens the new panel in place without sliding it across the bar.
- Keep app icons and widgets visible when a panel would crowd them out. Windows 11 can still expand other panels in the row when there is room.

## 0.10.10

Modified on 2026-12-28 from version 0.10.9.

- Open Windows 10 Start at its button, including left-aligned and crowded layouts. Float panels without moving or collapsing the bar. Keep the Windows 11 panel preference.
- Check each uncovered Windows 10 display for maximized windows behind the bar. Handle lost reservations, previous bar sizes and edge changes while respecting other app bars.
- Remove card, menu and panel shadows on both versions of Windows. Keep outlines, blur, animation and drag feedback.

## 0.10.9

Modified on 2026-12-28 from version 0.10.8.

- Keep popovers on the display and button that opened them as the row changes. Keep folder context menus at the click, even for apps with an icon beside Start.
- Reveal floating Quick settings from the configured edge on Windows 10 and 11. Keep subpages anchored and follow the Windows animation setting.
- Show red counts on the top-right of app icons and dots for attention requests without a count. Include folders and the overflow menu. Enable or disable App badges under Notifications.
- Prefer explicit unread totals from supported chat apps. Otherwise count distinct new Windows notifications until dismissed or until you visit the app. Keep Windows history intact.
- Keep counts local to the current session. Skip ambiguous shared app identities and avoid counting a repeated flash as a new message.

## 0.10.8

Modified on 2026-12-28 from version 0.10.7.

- Preserve a confirmed Windows 11 work area when a fullscreen app already spans the monitor. This keeps normal apps maximized at the right height across Alt+Tab. Release the edge for shifted or undersized games.
- Recognize maximized windows with unequal resize borders when Windows confirms their visible bounds. Retry a rejected adjustment without letting the app rewrite the proposed rectangle again.
- Remove the gray resize border above or below maximized Slack-style windows. Restore their Windows frame effects when they leave that layout, on exit and during crash recovery.

## 0.10.7

Modified on 2026-12-28 from version 0.10.6.

- Correct maximized windows that Windows has shifted by exactly one bar height without shrinking them, keeping the opposite edge on screen.
- On Windows 11, also check maximized windows stacked above a background fullscreen app, so a smaller foreground window no longer leaves their title bars underneath Desktop Bar.

## 0.10.6

Modified on 2026-12-28 from version 0.10.5.

- Keep Slack and other maximized Chromium windows clear of the bar when they try to resize themselves back to the whole display. This also covers custom title bars without a Windows system menu.
- Preserve focus, restore bounds and the fullscreen game behind the app. The adjustment applies to both top and bottom bars.

## 0.10.5

Modified on 2026-12-28 from version 0.10.4.

- Keep the title bar accessible in maximized apps that draw their own window frame, including Discord over a fullscreen game.
- Recheck the active window when an app finishes maximizing late or Windows changes the work area. Keep the game behind it at full size and leave restored windows and active drags alone.

## 0.10.4

Modified on 2026-12-27 from version 0.10.3.

- Pause at the configured screen edge in fullscreen and click Show bar. Move away to dismiss it. Disable the button in Settings → General.
- Show incoming notifications in a single click-through bubble at the top center of a fullscreen game. The bubble fades without revealing the rest of the bar.
- Keep Show desktop available when the row is crowded, including grouped widgets and tray changes.
- Check Windows 10 Show desktop requests after a fullscreen click and minimize the same game if it still blocks the desktop. Skip the check if another app has taken focus.

## 0.10.3

Modified on 2026-12-27 from version 0.10.2.

- Added Veyqn as an optional size below Small. It reserves 30 pixels at 100% scaling on either edge, with 16-pixel app icons by default.
- Matched the bar, menus, drop targets and fullscreen positioning to the new size. Existing sizes and saved layouts stay selected.

## 0.10.2

Modified on 2026-12-27 from version 0.10.1.

- Release inactive window previews, wallpaper textures and drag outlines.
- Resume deferred memory cleanup after a game, menu or screenshot closes. Recheck a second burst of activity after the cooldown if memory use remains high.

## 0.10.1

Modified on 2026-12-27 from version 0.10.0.

- Drop local files on a larger Recycle Bin target. The lid lifts, the preview shrinks and a checkmark shows when a drop is ready. Confirmation is still required.
- Distinguish empty and full bins and center the combined usage rings.
- Share icon artwork and compressed screenshots, close a leak during app discovery, and release offscreen thumbnails and graphics resources after use. Memory usage still depends on the current workload.

## 0.10.0

Modified on 2026-12-27 from version 0.9.7.

### Arrange your bar

- Right-click the bar and choose **Edit layout**. Drag Apps to the left, center or right. Set up each display, group neighboring widgets, enable auto-collapse or try a preset. Export a layout without sharing personal data.
- Scroll a long app list, search the overflow, create folders for pinned apps or review Windows pins before importing them.
- Use the Recycle Bin to restore a recent item. Dropping files on the bin asks for confirmation.
- Find more local shortcuts and installed games in Start, including Rocket League from Epic. Quick settings now shows microphone controls and the active keyboard language.

### Notifications and clipboard

- Fix a false notification access warning. Click **Quick settings → Notification history** or press **Win + N** with Windows key integration enabled.
- To avoid duplicate pop-ups, turn on **Notifications**, **Show in the pill** and **Pop-ups only on Desktop Bar** under **Settings → Notifications**. This temporarily changes eligible Windows app banner preferences while the listener is working. Windows keeps history. System alerts and apps that draw their own pop-ups can still appear.
- Set separate clipboard limits for text and files, pictures and retention time. Only pins survive a restart.

### Updating

Use **Settings → About → Check for updates**. If automatic updates are off, choose **Install on exit**. After the download finishes, quit and reopen the bar. The ZIP contains the unsigned Windows x64 executable, source and license. Tested on Windows 11 with simulated dual-display layouts. A physical Windows 10 dual-monitor setup remains unverified.

## 0.9.7

Modified on 2026-12-27 from version 0.9.6.

- Add a circular Downloads button after the apps. Drag it along the bar to move it or switch it off under **Settings → Bar → Islands**.
- Browse recent local downloads grouped by day. Search the full folder by filename, drag a copy into another app, or select an item in Explorer.
- Read names and metadata only while the panel is open. Skip unfinished downloads, hidden files and online-only items. Keep executable and shortcut clicks in Explorer.

## 0.9.6

Modified on 2026-12-27 from version 0.9.5.

- On Windows 11, keep a borderless fullscreen game in place when you Alt+Tab into a normal app on the same screen. The bar returns without asking Windows to move the game down.
- Keep the foreground app's maximized frame clear of the bar while the game remains behind it. Restore the usual work area when the game closes, minimizes or leaves fullscreen. Windows 10 retains its existing fullscreen and Windows key behavior.

## 0.9.5

Modified on 2026-12-27 from version 0.9.4.

- On Windows 10, handle a standalone Windows key tap in a foreground fullscreen app before opening Desktop Bar's Start panel. Keep shortcuts such as Win+E and Win+Shift+S available.
- Add **Check for updates** to Settings → About and Settings → Privacy. Show progress, the result and when to restart. With automatic updates off, choose **Install on exit** to approve a verified download for this session only.

## 0.9.4

Modified on 2026-12-27 from version 0.9.3.

- Keep Desktop Bar out of fullscreen games and videos while leaving the other monitor usable. A game dialog, floating widget or change of focus on the other screen no longer brings the bar back over the game.
- Check each display before reserving space at startup, when Explorer restarts and after a settings change. Prefer an uncovered monitor for Settings.
- Detect more borderless game windows, including windows shifted down by one or two bar heights. Check the position after Windows releases the edge and retry a missed correction without resizing the game or changing focus.
- Cancel outdated work-area requests during display changes. Check the final window position after rapid resolution and fullscreen transitions.

## 0.9.3

Modified on 2026-12-27 from version 0.9.2.

- Start Desktop Bar at Windows sign-in with a per-user logon task and no added delay. Keep the standard Windows startup entry as a fallback when task registration is unavailable.
- Keep **Start with Windows** in control of sign-in. Migrate an enabled startup entry during installation and respect disabled entries. A duplicate startup request leaves the running bar alone.
- Show the bar while Explorer starts. Wait for the real taskbar before replacing it, and preserve the reserved space when Windows repeats its startup notification.

## 0.9.2

Modified on 2026-12-27 from version 0.9.1.

- Hand repeat launches to the running bar as soon as it responds. Retry if the previous bar is still closing.
- Start graphics and taskbar recovery in parallel. Task Manager now identifies the independent helper as Desktop Bar Recovery. It releases the main executable on exit.
- Keep the Windows work area steady while an app opens. Check the reservation before launching an app and repair it if Explorer lost it. Avoid re-registering the bar after unrelated settings changes.
- Preserve the work area through brief startup frames that look fullscreen. Hide the bar and its input immediately for actual fullscreen windows.
- Check the launch display on mouse-down and perform any remaining wait on the launch worker. Check for the new window immediately, with a follow-up for slower apps.
- Fit a new, normally framed maximized window below the top bar if it still uses the exact previous monitor bounds. Leave restored windows, borderless games and popups alone.

## 0.9.1

Modified on 2026-12-27 from version 0.9.0.

- Give fullscreen games and videos the entire monitor, including the bar’s reserved space and input area. Keep other monitors usable.
- Check for fullscreen windows before reserving space during startup and when the display layout changes. Watch for fullscreen transitions on the same window.
- Correct a borderless fullscreen window displaced by one or two bar heights, including Rocket League. Preserve its size, focus and stacking order.
- Suppress temporary bar notifications on covered screens. Restore the normal bar or its auto-hide edge when fullscreen ends.

## 0.9.0

Modified on 2026-12-27 from version 0.8.2.

- Add an opt-in clipboard switch to setup and dedicated Clipboard settings. Enabling it also turns on Stash and draggable screenshot previews. Keep the Win+V shortcut configurable.
- Show the first snip even when the Snipping Tool editor has focus. Add a copy action to the preview and keep pinned images when editing.
- Keep unpinned copies in memory for up to 72 hours or until exit. Protect saved pins and their images with Windows DPAPI. Clean up temporary PNGs used for sharing.
- Respect private clipboard and drag formats, skip known password managers and filter likely credentials. Request that Windows exclude copied login codes from clipboard history and cloud sync. Detection can miss secrets.
- Use a temporary Windows Wi-Fi profile for a new connection. Ask Windows to save it for the current user only after the connection succeeds.
- Remove online feeds and web search. Keep the local calendar, file search, media controls, notifications and local usage sources.
- Add automatic updates from [this fork's GitHub releases](https://github.com/k1ri2o/smooth-v2/releases). Verify the executable's size and SHA-256 digest against release metadata. Turn off updates in Privacy or About settings.

## 0.8.2

Modified on 2026-12-27 from version 0.8.1.

- Preserve the previous window when a third app briefly takes focus while Alt+Tab is held. Activating that third app normally still moves it to the front of the list.

## 0.8.1

Modified on 2026-12-27 from version 0.8.0.

- Order Alt+Tab by recent foreground use. Always-on-top windows are available without taking priority just because they float above another app.
- Show separate bar buttons for browser profiles, floating browser previews, hosted apps and windows with distinct icons. Prefer the window’s own artwork and preserve custom icon choices.
- Protect other profiles in a shared process by offering window-level close actions and hiding End task.
- Give previews opaque backgrounds. Clear stale thumbnails when switching or filtering windows, and show fallback icons only when Windows cannot provide a preview.

## 0.8.0

Modified on 2026-12-27 from version 0.7.0.

- Restore music controls and enable the spectrum by default for new configurations. Seven bands respond to live playback through WASAPI loopback. Audio stays in memory and the analyzer never opens a microphone.
- Make quick Alt+Tab taps switch windows even if Alt is released before the picker appears. Keep a stationary pointer from changing the selection.
- Keep Windows in charge of snipping and its keyboard shortcuts. Opening the native snipping overlay no longer triggers bar auto-hide.
- Restore optional clipboard history, draggable screenshot previews, Windows notifications, local login code suggestions, screen time and recent files. These features start off. Win+V and Win+N stay with Windows until their corresponding features are enabled.
- Restore optional weather, public GitHub contributions, subscribed calendars, AI usage limits and T3 Code agent alerts. Town and GitHub searches require Enter. The Claude Code integration backs up the previous status line and restores it on disconnect or uninstall if still in use.
- Restore manual display names and Home tabs. Keep long task and calendar lists scrollable. Add translated privacy controls and explanations across all supported languages.

See the [privacy and storage guide](README.md#privacy) for defaults and the files each feature uses.

## 0.7.0

Modified on 2026-12-27 from version 0.6.0.

- Center the full visible row on each screen, including when a panel expands or widgets stop fitting. Keep fractional coordinates through layout and reserve stable space for changing numbers.
- Remove drop shadows from the floating bar. Keep shadows on separate panels and menus.
- Make the full app button clickable. Use the current foreground and minimized state when switching windows, skip closed windows and ignore hidden popups.
- Slide the bar vertically during hide and reveal. Delay hiding on brief overlaps and let a change of direction continue from the current position.
- Restore the bar after Show Desktop and display changes. Keep the other screens clickable when a game covers one display. Wrap window previews to fit smaller screens.
- Give Desktop Bar its own executable, Windows identity and settings folder. Remove promotional links and automatic update checks.
- Remove clipboard and screenshot history, notification scanning, usage tracking, recent-app history and external data integrations. Leave Win+V and Win+N to Windows. Make music controls, file search and browser search opt-in.
- Keep settings, pins, to-dos and calendar entries locally. Improve recovery if a display or the shell fails to start.

Earlier changes are in the repository history.
