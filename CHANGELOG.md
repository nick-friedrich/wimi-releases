# Changelog

Downloads for every version are on the [Releases](https://github.com/nick-friedrich/wimi-releases/releases) page.

## 1.12.0

Plug in a monitor, close the lid, come back: your windows now stay in their workspaces, in the order and size you left them. And ⇧-click opens an app beside the window you're using instead of replacing it.

### New
- **⇧-click opens beside.** Hold ⇧ and click an app in the Dock or the workspace bar: its window opens in the next slot of your layout, and the window you're using stays where it is. Handy for drag and drop. Also as Open Beside in a parked window's right-click menu.

### Improved
- Wimi remembers how your windows were arranged on each set of monitors, and puts them back when you connect or disconnect one.
- **⌥Tab starts in your workspace.** With windows grouped by workspace, the switcher now lists the current workspace first and goes through its windows before the others.
- **A simpler Layout tab.** The drawer shows five common layouts first and swaps in the ones you use. Show All Layouts has the rest. Presets, Apply to… and New Layout moved into the … menu at the top, Dwindle and Canvas into the More tab, and the focused window's border is now only in Settings → Appearance.
- **A shorter Settings sidebar.** Window Switcher, Window Buttons, Dock Controls, App Rules and Configuration are now grouped under Advanced.

### Fixed
- Connecting or disconnecting a monitor, or closing the lid, no longer moves windows to another workspace.
- Scrolling keeps the order and widths of its windows when monitors change.
- Opening the lid with monitors connected no longer resets a workspace to your default layout.
- Pinning a workspace to another monitor keeps the order and sizes of its windows.
- **Ready for macOS 27.3.** If macOS blocks Wimi after the update, your layouts and workspaces now come back as soon as you allow it again, without restarting Wimi. Settings shows the new name of the permission and tells you when Wimi may only control some apps.
- ⌥Tab scrolls to the selected window when it's further down the list.
- With several monitors, the workspace bar no longer shows a workspace as empty while it's open on another monitor.

## 1.11.1

Getting started with Wimi is quicker and calmer: the welcome tour is down to three short steps, and on new installs a layout leaves your other macOS Spaces alone.

### New
- Right-click a window in the workspace bar to quit its app, or right-click the bar itself to quit Wimi.

### Improved
- The welcome tour is much shorter: allow access, click a layout, open the drawer, done. Undo sits right next to the layouts. Shortcuts, Scrolling, the workspace bar, workspaces and extensions are optional lessons at the end.
- New installs: a layout now arranges only the macOS Space you're on and leaves your other Spaces alone. If you already use Wimi, nothing changes; turn it on in Settings → Layouts → Separate layout on each macOS Space.

### Fixed
- With a separate layout on each macOS Space, a Space you add later no longer takes over the first Space's layout.
- Put Everything Back in the welcome tour now restores your layouts on every macOS Space, not just the one you're on, and on displays pinned to a workspace.

## 1.11.0

Learn Wimi by using it: a new welcome tour walks you through the drawer, layouts and workspaces with your own windows. Switching layouts got quicker too, and Wimi stays out of the way in games.

### New
- The welcome tour is now hands-on. Open the drawer, set up your Hyper key, arrange your windows, choose where the drawer and the workspace bar go, and send a window to another workspace. One click puts everything back. Open it anytime from the menu bar icon → Help → Welcome Tour….
- Choose which layouts Hyper J and Hyper ⇧J go through, in Settings → Layouts or by right-clicking a layout.

### Improved
- One click on a tab in the drawer's Layout page now switches right away: Off, Fixed, Scrolling, Dwindle or Canvas. Fixed brings back the fixed layout you used last.
- Hyper J now goes through fixed and custom layouts only. From Scrolling, Dwindle or Canvas, it brings back your last fixed layout. You can add Scrolling and Dwindle again in Settings → Layouts.
- Pinned apps have their own place in the workspace bar, left of the windows, in every workspace and layout. Their icons keep their color, and a dot below shows which apps are running.
- For new users, the 7-day Pro trial starts once you give Wimi Accessibility access, not when you first open it. Running trials don't change.
- New installs send up to four anonymous events instead of one: setup started, trial started, first layout, and still in use after three days. Turn them off on the welcome screen or in Settings → General → Privacy.

### Fixed
- While macOS Game Mode is on, the drawer no longer opens when the pointer reaches the edge, and Wimi's shortcuts and ⌥Tab go to the game. They're back as soon as Game Mode turns off.

## 1.10.1

A small update that makes updating Wimi easier.

### Improved
- Check for Updates… is now directly in the menu bar menu instead of under Help.

### Fixed
- Update windows open in front of your other windows instead of behind them. On automatic checks they don't take the keyboard focus. This works from the next update on: if you can't see the window while updating to this version, look behind your other windows.

## 1.10.0

Give the red, yellow and green window buttons a new job, so you can use your layouts with just the mouse.

### New
- Window buttons can do Wimi actions. Turn on each one you want in Settings → Window Buttons; all are off by default.
  - Green makes a window in a layout full size, and clicking again puts it back. Double-click for macOS full screen.
  - Yellow parks the window in its layout instead of sending it to the Dock. In Scrolling and Canvas it still minimizes.
  - Red quits the app when you close its last window. Apps can still ask about unsaved changes, and you choose which ones keep running, such as Music or Messages.

### Improved
- In Scrolling and Canvas, previews between displays keep updating after you stop scrolling.

### Fixed
- An app that isn't responding no longer holds up Wimi for up to a minute when it starts, or for several seconds when it quits.
- On multiple displays, a window whose toolbar stayed visible in the bottom-left corner is now hidden at the far right instead.
- The update window no longer opens partly hidden behind the Settings window.

## 1.9.0

Make any window full size and back with one shortcut, choose exactly what Wimi tiles, and put the drawer and the workspace bar where you want them.

**Syncing your settings file between Macs?** Update Wimi on all of them before syncing again. This version upgrades the file to a new format that older versions can't read. Your old file is kept as `config.v1.json`.

### New
- Hyper Return makes the focused window full size, and pressing it again puts it back exactly as it was. Works in Scrolling, Canvas, Staged and all split layouts. You can also right-click a window in the workspace bar or the drawer. Change the key in Settings → Shortcuts.
- Show the workspace bar on all displays, only those with an active layout, or specific displays you choose in Settings → Workspace Bar. Right-click the bar to change displays or hide it on that monitor.
- Tile only the apps you pick: set Tile automatically to “Only selected apps” in Settings → Layouts. Everything else floats until you join it yourself. The default stays all apps except your floating ones.
- Open the drawer from any edge or in the center, and set the strip and hover edge independently. You can also double-tap the Caps Lock Hyper key to toggle the drawer.
- Make the focused window bigger or smaller in 5% steps with Hyper + and Hyper - in Scrolling and Staged. The keys follow your keyboard layout, and you can change them in Settings → Shortcuts.

### Improved
- Adjust the Liquid Glass tint in Settings → Appearance.
- The centered drawer keeps its size across tabs and shows windows and workspaces in grids.

### Fixed
- Hyper F puts a floated window back where it was: in Scrolling between the same neighbors at its old width, in other layouts in its old slot. Before, it came back in the wrong place at half width.
- Window previews at display edges in Scrolling and Canvas are now sharp instead of slightly blurry.

## 1.8.0

Control Wimi from the terminal, keep your settings in a text file, and follow windows as they move between layouts and workspaces.

### New
- Your settings are now a text file: `~/.config/wimi/config.json`. Edit it in any editor, keep it with your dotfiles or let an AI agent change it, and Wimi applies it when you save. Changes you make in Settings are written back. A mistake in the file is explained and changes nothing.
- Back up, restore, import and export settings in Settings → Configuration. Wimi keeps the last 30 versions by itself.
- The `wimi` command controls Wimi from scripts, the terminal or an AI agent: list and move windows, switch workspaces, apply layouts and presets, and change settings. Turn it on in Settings → Configuration.
- With shared-edge previews enabled and Screen Recording access, choose Left, Center or Right for the active window in Scrolling from the drawer, Settings or the Layout menu. Automatic keeps the existing behavior.

### Improved
- Scrolling and Canvas do less work when your Mac is busy or you quickly reverse direction.
- Both Dock controls now slide in and out with the Dock instead of lingering after it hides.
- With Screen Recording access, enhanced window animations also cover parking, restoring and cycling parked windows with Hyper P.
- Faster workspace switching with a shorter slide and parallel snapshots across displays.
- With Screen Recording access, Wimi slides snapshots between workspaces and animates each window’s position and size when switching layouts or swapping two windows on the same display. Turn off “Enhanced window animations” in Settings → Appearance to keep the individual window animation.
- Settings → Appearance now offers to allow Screen Recording when enhanced window animations need it.

### Fixed
- Dragging a window or moving it by shortcut into Dwindle now splits the target tile when space is available.
- Avoid stretching old window snapshots during restore and at shared display edges after startup.
- Recover newly visible windows that miss automatic tiling in an already managed app, including Safari.

## 1.7.0

Dwindle tiling, layouts for your whole desk, app rules, and much better keyboard control across displays.

### New
- Try Dwindle, a tiling layout without fixed slots (Pro). Each new window splits the focused tile. Drag shared edges to resize neighbors, flip the layout, or change the direction of a split. When you unplug a display, its windows wait behind your tiles instead of shrinking them.
- Save the layouts of all your displays as a named preset and restore it from the Layout menu or with a shortcut (Pro).
- Apply a layout to all displays or macOS Spaces from the drawer’s Layout tab. Set a default for new displays and Spaces in Settings → Layouts.
- Right-click a window and choose Always Open [App] In to send it and future windows from that app to a workspace. Manage assignments in Settings → App Rules. Choose a workspace with Keep in Background to avoid automatic switches.
- Settings windows and menu bar utilities that Wimi recognizes float instead of taking a slot. Change this in Settings → App Rules, or use Join Layout for a single window.
- Cycle parked windows in the focused slot with Hyper P, or Hyper ⇧P to go back. Hyper M focuses the next display.
- Switch to the next or previous workspace with Hyper W or Hyper ⇧W. Both skip pinned workspaces. Change any of these in Settings → Shortcuts.
- Let the mouse pointer follow when a shortcut moves the focus. Turn on Move pointer to the focused window in Settings → Shortcuts.
- Switch workspaces and change layouts beside the Dock with Dock Controls, even with the workspace bar off. Right-click either side to hide the background or open its settings.
- Choose Minimal, Dock Controls or Workspace Bar during the Welcome Tour.
- Identify Displays briefly shows the number and current layout on each screen. Display menus now include positions such as Left and Right for simple arrangements.
- In Settings → Layouts, turn on “Preview windows between displays” to see and click the part of a Scrolling or Canvas window left at a shared edge. Off by default. Requires Screen Recording access.

### Improved
- Choose a display in the drawer’s Layout tab to change its layout from any screen. Hover over a numbered display to see which monitor it is.
- Make the workspace bar’s app icons bigger with the Icon size slider, or pick a preset from the bar’s right-click menu.
- Fade the workspace bar’s background, down to none at all for a transparent bar like the macOS menu bar.
- The workspace bar has its own Settings page with its options, appearance and pinned apps.
- Liquid Glass bends the desktop around the edges of the drawer, Dock Controls and workspace bar on supported macOS 27 systems. You can fade the glass without dimming the controls.

### Fixed
- Switching workspaces from a pinned display now moves keyboard focus to the workspace you switched to, even when it’s already visible.
- Closing a window brings back the one it displaced, even if another slot parked a window more recently. Wimi also notices windows that close without telling it.
- Windows with tabs, like in Finder, keep one place in a layout. Switching, opening or closing tabs no longer moves the window to another slot or leaves an empty column in Scrolling.
- Wimi now rechecks parked windows when your Mac or displays wake up, even if the display arrangement stayed the same.
- The drawer’s icon bar stays inside the screen edge when the Layout tab is open.

## 1.6.1

Hidden windows stay out of sight on side-by-side monitors.

### Fixed
- Fixed a bug that left parts of hidden windows visible along the bottom of the next screen when macOS moved their title bars up.

## 1.6.0

Keep one workspace on a second display, let background apps work without interrupting you, and run commands by name from the drawer.

### New
- Right-click a workspace and choose Pin to Display to keep it visible while your other screens switch together. Wimi remembers the pin when you reconnect.
- Press Hyper K (⌃⌥⌘K) or ⌘4 in the drawer to search shortcuts by action or key. Click a result or press Return to run it, even without an assigned shortcut. Extensions now use ⌘5–⌘9 and Settings uses ⌘, (Command-comma).
- Toggle macOS Dock auto-hide with Hyper ⇧B (⌃⌥⇧⌘B). Search for Dock in Settings → Shortcuts to change it.
- Open Workspaces with ⌘2 in the drawer to name workspaces, preview layouts, drag windows between workspaces and manage background behavior. Layout moves to ⌘3.
- Find Windows, Workspaces and Layout in the same order in both bars. Right-click a window or workspace for its actions, and choose between Fixed templates, Scrolling and experimental Canvas in Layout.
- Search Settings → Shortcuts by action or key combination. Show or hide the Workspace Bar with Hyper B (⌃⌥⌘B), or record your own shortcut.
- Right-click a workspace number and choose Keep in Background to prevent apps from switching workspaces on their own. You can still switch with ⌘Tab, a Dock icon click or Wimi.
- Choose Apps, Clipboard, Emoji, Keep Awake and Calendar during setup or in Settings → Extensions. New installs start with all five off.

### Improved
- Right-click a floating window and choose Join Layout to put it back in the active layout.
- The Drawer now uses one compact size. Top and bottom Drawers show all the same window and workspace controls as side Drawers.

### Fixed
- The drawer stays open while you move into a context menu or submenu outside its edge.
- Windows that reappear while parked keep their original workspace when you switch back and forth.

## 1.5.2

Windows stay where they are when Wimi updates itself.

### Improved
- Restarting Wimi after a crash, and updates from this version on, leave your windows where they are: a Scrolling strip, parked windows and other workspaces no longer jump onto the screen and back. (This update itself still brings them out once.)

## 1.5.1

A fix for Scrolling and Canvas.

### Fixed
- Scrolling and Canvas: quitting an app no longer makes the view jump to the app you used before it. The window next to it gets the focus instead.

## 1.5.0

A wallpaper for every workspace and macOS Space, and windows that come back where you left them.

### New
- Wallpapers for each workspace, macOS Space and display (Pro). Choose one folder and everything gets its own picture from it, in order or at random, changing as often as you like. Or pick images one by one. Turn it on in Settings → Workspaces. Wimi never changes your macOS wallpaper.
- Reopen windows where they were (Pro): when you open an app again, or after a restart, its windows return to their workspace and place in the layout. Off by default, in Settings → Workspaces.
- A separate layout on each macOS Space: quarters on one, 2/3–1/3 on the next. Off by default, in Settings → Layouts.

### Improved
- With windows grouped by workspace, the switcher lists those on other macOS Spaces in their own "Other Spaces" group, and ⌥Tab starts at the window you used before.

### Fixed
- With windows from all macOS Spaces in the window switcher, ⌥Tab now offers the window you just left on another Space next, instead of listing other Spaces' windows last.

## 1.4.4

Canvas fixes from your reports, plus a simpler menu bar.

### Fixed
- Canvas: swiping or scrolling past windows no longer focuses them, so long swipes stay smooth instead of stalling, jumping back or switching apps.
- Canvas: clicking a window that's partly on screen no longer scrolls the canvas. A window wider than the screen stays where you scrolled it.
- Canvas: Spread out now separates windows whose app won't let them get as narrow as the canvas asked (they used to stay overlapping).
- Canvas: resizing a window whose other side touches the screen edge no longer scrolls the canvas and pushes the windows around.
- Canvas: Join layout keeps the window where it is and at its size.
- Canvas: while you move a window, the canvas scrolls only with the pointer at the screen edge, no longer when the window itself touches it. A window let go partly off screen stays there instead of sliding into view.

### Improved
- Wimi now has a single menu bar item. The workspace number and the keep-awake timer show next to its icon, and its menu switches layouts on each display, joins all windows, shows the desktop, switches workspaces and moves the focused window to another one.
- You can use Wimi from just the menu bar, just the drawer or just the workspace bar. The drawer can be turned off (Settings → Drawer, or the menu bar); shortcuts and ⌥Tab still open it.
- The workspace bar's right-click menu adds Keep Awake and the drawer's settings.
- The Wimi Pro trial is now 7 days for new installs. If your trial already started, it keeps its 30 days.
- The License tab says when the launch price ends and what Pro costs afterwards.

## 1.4.0

Try Canvas, a new experimental layout where windows stay wherever you put them on a desktop wider than your screen.

### New
- Canvas layout (Pro, experimental): your desktop becomes a canvas wider than the screen. Windows keep any position and size and can overlap. Drag a window past the left or right edge to make room, hold Hyper and push the pointer against an edge to scroll, and use Close gaps and Spread out in the window switcher to tidy up. A help box explains it the first time you choose it. Canvas sits below the other layouts and isn't part of Next / Previous layout. Tell us how it works for you.

### Improved
- The drawer's bottom button row now shows on every tab, with Show desktop and Join all windows in it. The row wraps to a second line when it runs out of room.

## 1.3.0

Switch workspaces with a swipe, keep your favorite apps in the workspace bar, and find every setting in the new Settings sidebar.

### New
- Switch workspaces with a three- or four-finger swipe on the trackpad, like Spaces (Settings → Workspaces). Settings shows which macOS gestures to turn off and links to Trackpad settings.
- Pin apps to the workspace bar. Pinned apps lead the window row: their windows show in their spot, and without a window in the workspace they show as a gray icon that opens the app or brings it forward. Pin from a window’s right-click menu, Settings → Workspaces or your Dock’s apps.

### Improved
- Settings has a sidebar instead of tabs, with its own pages for Appearance, Drawer, Window Switcher, Layouts and Workspaces, and stays above other windows while it's open.
- Scrolling: choose three or four fingers for the trackpad swipe. Settings warns when a macOS gesture uses the same fingers and links to Trackpad settings.
- The window switcher’s footer now uses compact icon toggle buttons, with setting names on hover.
- Parked and minimized windows in the workspace bar now show at full color instead of faded.
- If Wimi loses its Accessibility permission, Settings, the welcome tour and the access-needed screen now explain how to get it back, and can reset the permission for Wimi alone.

### Fixes
- Windows could be assigned to the wrong workspace and stay off-screen when an app adjusted their parking position on multi-display setups.
- Windows missed while an app was starting now join their layout when activated, with longer launch checks for slow-starting apps.

## 1.2.0

A new Scrolling layout you can move with your fingers, and a workspace bar you can shape to your liking.

### New
- Scrolling layout (Pro): windows sit side by side as columns on a strip wider than the display, always starting at a window's left edge, with the next one peeking in on the right. Scrolling moves the whole strip in one smooth motion that follows quick key presses without waiting. Hyper ← / → and clicking a window scroll it into view; Hyper ⇧ ← / → moves a column along it, and you can drag a window between columns or onto another display's strip. New windows open next to the focused one. Resize a window to change its column's width, or use Column wider / narrower (⅓, ½, ⅔, full) from search or a shortcut you assign.
- Hold Hyper and scroll over the Scrolling layout to move the strip with your fingers; let go and it glides on and settles at a window's edge. A mouse wheel moves one window per notch. Optionally, a three-finger swipe does the same without a key. Trackpad, mouse and swipe speeds are in Settings → Windows → Scrolling layout.
- Hyper ⇧ + arrow keys now send the focused window to the next display in that direction once there is no other window that way in its layout. It takes the nearest empty slot of a layout there, or floats at the same spot on a display without one.

### Improved
- Switching to Scrolling keeps your windows' sizes: a window comes in as wide as it was in the previous layout, and widths and column order you set in Scrolling come back when you return to it from another layout. Choosing Scrolling again while it's active still sets every column to half.
- The workspace bar lists a Scrolling display's windows in the order of its columns, and dragging a window along the bar moves its column on the strip.
- The workspace bar can center its windows (Alignment in the bar's right-click menu, or Settings → Windows → Workspaces).
- The workspace bar's options open with a right-click anywhere on the bar, replacing the ⋯ button. The workspace numbers, the layout menu and the clock can each be hidden (right-click → Show, or Settings).
- Liquid Glass in the workspace bar is now see-through glass that bends the desktop at its edges; on macOS 27 it looked the same as frosted Glass.
- Layouts feel quicker: switching layouts several times in a row goes straight to the last one, windows of all apps start sliding together, and Hyper arrow presses made in quick succession are no longer dropped.

### Fixes
- Chrome and Firefox windows could be seen flying to the screen corner when another window took their place in a layout.

## 1.1.0

Design your own layouts, keep windows clear of third-party docks, and find out when another app is using Wimi's shortcuts too.

### New
- Custom layouts (Pro): make your own layout from up to four columns of one to three stacked windows, and drag its dividers to set the sizes. Start from the New Layout card in Layouts, right-click a layout to edit or copy it, or click Save as Layout to keep the shape you've dragged your windows into. Custom layouts work in search, the workspace bar menu and Next / Previous layout.

### Improved
- Screen margins: in Settings → Windows, set how much space layouts leave free at the top, bottom, left and right of each display, so windows stay clear of third-party docks such as DockDoor or other bars that cover them.
- When another app, such as Raycast or Rectangle, reacts to one of Wimi's shortcuts and moves your windows too, Wimi now tells you once and names the window managers that are running, so you can remove the duplicate shortcut.

### Fixes
- A window too big for its slot no longer trades places with its neighbor when you focus it with Hyper + arrow keys.
- Temporary license-server errors, rate limits and firewall responses no longer remove an activated license. Failed deactivation keeps the license and activation ID so you can retry.
- Turning on Hyper no longer erases other key remappings, such as `hidutil` remaps or macOS's per-keyboard modifier key settings. Turning it off or quitting restores the previous Caps Lock mapping.
- Entering a license key for a different product no longer uses up one of that key's activations.
- Unplugging an external keyboard no longer releases Hyper or modifiers you're holding on another keyboard.

## 1.0.2

Layouts that leave your windows usable: they get their size back when they leave a layout, and apps that can't shrink to fit no longer push their neighbors off screen.

### New
- Reset a layout's window sizes, for example to get 2/3 – 1/3 back after dragging it to halves: choose the active layout again (click it, pick it from the workspace bar or press its shortcut), press Hyper 0 (⌃⌥⌘0), or search "Reset layout sizes". Change the key in Settings → Shortcuts.
- New setting in Settings → Windows, "Put windows back when quitting Wimi": tiled windows return to where they were before Wimi arranged them.
- What's New… in the menu bar menu opens the changelog at getwimi.app/changelog, in case you closed the update notes too quickly.

### Improved
- Apps that can't get as small as their slot (Notion, Xcode) now overlap the window next to them instead of squeezing it or pushing it off screen, so every window stays usable. The window you're using stays on top; click the other to bring it forward. A warning sign in the workspace bar, the window switcher and the Layouts view says which app needs more room.
- Turning a layout off puts every window back where it was before Wimi tiled it, not just the hidden ones.
- With "Moving a window yourself: Takes it out of the layout", dragging a window out of its slot gives it back its original size.

## 1.0.1

Fixes for setups with several displays, and faster workspace switches.

### Improved
- Switching workspaces starts about twice as fast, and windows of apps with windows in both workspaces (Safari, Finder) no longer pause mid-slide.
- The first time Wimi hides a window, it offers once to open Desktop & Dock settings if "Group windows by application" is off, which keeps Mission Control readable.

### Fixes
- Hidden windows no longer stay visible or move to another workspace when a display's bottom corners are blocked by its neighbors, as can happen with three monitors or a laptop above a wider display.
- Dragging a tiled window to a display without a layout gives it back the size it had before the layout.
- Dragging a staged window to a smaller display no longer snaps it back or shrinks your saved staged size.
- Windows that Wimi places freely (dragged to a display without a layout, or popped out) no longer cover the workspace bar.
- Windows waiting behind a layout in another workspace stay in that workspace when a display disconnects.
- Switching workspaces tries again if a busy app missed the move, so its window doesn't stay hidden.

## 1.0.0

Wimi 1.0: free to use, with Wimi Pro for the power features. Everyone gets 30 days of Pro to try it, and for six weeks Pro is half price.

### Free and Pro
Wimi stays free: the drawer, the window switcher with live previews and ⌥Tab, search, the app launcher, emoji, Keep Awake, the Hyper key, and the Fullscreen, Staged and Halves layouts.

**Wimi Pro** adds:
- **Advanced layouts:** thirds, quarters, 2/3–1/3, stacked and main+side.
- **Staged window size:** size the staged window with a slider in the Layouts drawer or by dragging its edges. Each display and workspace keeps its own size. This replaces the Small/Medium/Large setting.
- **Workspaces** and the **workspace bar**, including the workspace number in the menu bar.
- **The always-visible strip.**
- **Clipboard history.**
- **Glass themes:** Glass, Liquid Glass, Sheet and Midnight.

Pro is **$19.99 once** (plus tax): no subscription, and your key works on two Macs. **Launch offer: $9.99 with the code LAUNCH50 until December 22.** Buy it from Settings → License, where you also enter your key.

**Updating from a beta?** Thank you for testing! Everything stays unlocked for 30 days from this update. After that, Wimi keeps working on the free plan, and your Pro settings (layouts, workspaces, the bar, your theme) wait for you until you buy. Nothing is deleted.

### New
- **Settings → License:** see your trial, buy Pro and enter your key. The sparkle button above Settings in the drawer takes you there.
- **Settings → Feedback:** email us from your mail app (or copy the address) or report a bug on GitHub.
- With all workspaces shown, the window switcher can list windows most recently used first instead of grouped by workspace ("Group by workspace" in the drawer footer and Settings → Windows). The workspace bar keeps its grouping.
- The welcome tour ends with a page about Wimi Pro and where your trial stands.

### Improved
- The drawer can reopen on the tab you left it on: Settings → General → Open in → Last used tab. Scrolling over the drawer's tab bar switches tabs.
- The drawer's see-through backgrounds (Transparency, Sheet, Glass, Liquid Glass) have a half-transparent wash behind the content, so text stays readable over a bright desktop.
- Wimi sends one anonymous event when your trial starts, so we know how many people try it: the event and the Wimi version, nothing else. Turn it off on the welcome screen or in Settings → General → Privacy.

### Fixes
- Steam's windows show up in the window switcher and join layouts. Steam draws them from a helper process with its own title bar, which Wimi used to skip.
- ⌘Tab or a Dock click to Finder switches to the workspace holding its window, like every other app. Clicking the desktop still doesn't switch.

## 0.5.0

### New
- **Top and bottom (experimental):** the drawer can open from the top or bottom edge, handy as an app launcher. The always-visible strip follows it and stacks with the workspace bar.
- **Clock and calendar:** an optional clock in the workspace bar; click it for a month calendar. Settings → General → Clock & Calendar.
- **Calendar in the drawer:** a Calendar mode with week numbers and optional calendar events.
- **Reorder the workspace bar** by dragging its windows, also into another workspace's group.
- **Collapse the workspace numbers** to the ones with windows.

## 0.4.0

### New
- **Workspaces (early):** Hyper 1–9 switches between nine workspaces, Hyper ⇧1–9 sends the focused window to one. Each workspace keeps its own windows and its own layout on each display; search finds windows in all of them.
- **Workspace bar (optional):** a bar at the top or bottom of every display with the workspaces, that display's windows and a layout menu. Drag a window's icon onto a workspace number to send it there.
- **Strip on every display:** Settings → General → Bar display → All displays gives each display its own always-visible strip with just that display's windows.
- **Floating apps:** choose apps in Settings → Windows whose windows stay out of layouts.
- **New backgrounds:** Midnight and Liquid Glass (macOS 26 and later). Settings → General → Theme.

### Improved
- The drawer has a roomier look: corners that match your windows, more padding, bigger search results and clipboard cards.
- The always-visible strip and workspace bar use much less CPU.
- The emoji picker shows six bigger emoji per row.

### Fixed
- The welcome window comes back at the step you were on when macOS reopens Wimi after granting a permission.
- Show desktop also clears Finder's windows and no longer leaves apps hidden.
- Unhiding an app no longer brings back windows a layout had parked.
- Dialog sheets that would hang off the screen now fit.

## 0.3.1

### New
- The menu bar menu has **Get Launch Discount…** (join the 1.0 launch list for 50% off) and **Send Feedback…**.

### Fixed
- **Show desktop** brings back every window you could see (all windows of a split layout), not just the front one.
- The **Hyper key** no longer fails silently on external keyboards without Input Monitoring access: Wimi asks for it, and Settings shows a warning with a link to grant it.

## 0.3.0

### New
- **Automatic updates:** Wimi checks for new versions once a day and offers to install them. Turn it off or check by hand in Settings → General, or use Check for Updates… in the menu bar. Coming from 0.2.0 or earlier, install this version manually once.
- **Show desktop:** Hyper D (or the button in the drawer header) hides every app. Press it again to bring back the window you were in.
- **Float / join with one key:** Hyper F floats the focused window out of its layout and puts it back in.
- **Join all:** a button in the Windows drawer and the window strip puts every window into the layout of its screen, including floating ones.
- New app icon and a ribbon menu bar icon.

### Improved
- Layouts mode: pick a layout with the arrow keys.

### Fixed
- Buttons in the drawer show their description on hover.

## 0.2.0

### New
- **Window animations:** windows slide into their layout slots, and windows coming back into a layout enter from the screen edge in front of the one they replace. Turn it off or pick the entry edge in Settings → Layouts. Off automatically with Reduce Motion.
- **Swap windows:** Hyper ⇧ + arrow keys swap the focused window with the window in that direction (1 | 2 → 2 | 1).
- **Rotate windows:** Hyper R rotates every window in the layout one slot on, clockwise; Hyper ⇧R rotates back.
- **Pop out window:** a button on window cards (and an optional shortcut) floats a window out of its layout. **Join layout** brings it back.
- **Suggested shortcuts:** Search, Clipboard, Emoji, Layouts and next / previous layout are bound to Hyper chords by default. Restore them anytime in Settings → Shortcuts.
- Opening the drawer by resting the pointer at the screen edge can be turned off.

### Improved
- Hyper + arrow keys wrap around past the edge of a split layout. In Staged and Fullscreen, ← / → step through the hidden windows, which now slide in on top.
- Apps with a minimum size no longer spill over their neighbor: the divider moves to make room, and the window you're using stays on top if they still can't all fit.
- Clearer explanation of the Hyper key.

### Fixed
- Hyper + arrow keys did nothing on some Macs because Wimi couldn't tell which window was focused.

## 0.1.2

First public release.

- Welcome window on first launch to help set up permissions.
- Reopening Wimi while it is running shows a window, so it can always be found again.
- Clipboard history is opt-in (off by default).
- Layouts: windows move across displays instead of swapping, windows can be released from a layout, and a sidebar **Join layout** action.
