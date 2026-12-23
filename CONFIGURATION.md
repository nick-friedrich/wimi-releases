# Settings file and `wimi` command

## The settings file

Your settings live in `~/.config/wimi/config.json`. Edit them in any editor: Wimi applies the file as soon as you save it, and writes changes you make in the app back to it.

```json
{
  "$schema": "https://getwimi.app/schema/v2.json",
  "version": 2,
  "layouts": {
    "gap": "medium",
    "floatingApps": ["com.apple.systempreferences"]
  },
  "workspaces": {
    "names": { "1": "Code", "2": "Chat" },
    "appRules": { "com.apple.dt.Xcode": 1, "com.tinyspeck.slackmacgap": 2 }
  },
  "shortcuts": {
    "focusLeft": "hyper+h",
    "focusRight": "hyper+l",
    "showDesktop": null
  }
}
```

- **Upgrading from v1** saves the original as `config.v1.json` beside your settings and updates the version and Wimi schema link automatically. Older Wimi releases reject v2 files. Upgrade all Macs before sharing a v2 file, or keep separate copies.
- **Autocomplete:** editors such as VS Code read the `$schema` line and suggest settings and values. [The schema](https://getwimi.app/schema/v2.json) also lists every setting with its default.
- **Settings you leave out** keep their current value. To go back to a default, use `wimi config reset SETTING`.
- **Mistakes** change nothing. Settings → Configuration and `wimi config validate` say what's wrong, and your last working settings stay active.
- **Shortcuts** are written as `hyper+shift+left` or `cmd+alt+k`. `hyper` is Control, Option and Command together; `null` means no shortcut. Keys are named by their position on a US keyboard.
- **Dotfiles:** the file can be a symlink. Display IDs differ between setups; entries for displays that aren't connected do nothing.
- **Asks first:** Wimi confirms with you before the file can start or stop clipboard recording, or keep its history on disk.
- **Stays on each Mac:** your license, wallpapers, launch at login and update checks.

Wimi keeps the last 30 versions. Restore one, or import and export a file, in Settings → Configuration.

## The `wimi` command

Turn it on in Settings → Configuration and choose Install. Programs you run can then see your window titles and control windows through Wimi.

```bash
wimi windows                                  # every window, with its ID and workspace
wimi focus t3 code
wimi move slack --workspace 2
wimi move safari --title Apple --display 2 --slot 1
wimi workspace 3
wimi layout halves
wimi config set layouts.gap large
wimi config export > wimi-backup.json
wimi help                                     # everything else
```

Part of an app's name is enough, and capital letters, spaces and punctuation don't matter. `wimi focus` also finds window titles and picks the window you used last. The commands that change a window stop and list the matches if there are several. Workspaces can be given by name too.

Add `--json` for output a program can read. Commands wait until the change is done and fail with a message if it didn't work.

### With an AI agent

Tell your agent that `wimi help` and `wimi config schema` explain everything, then ask for what you want:

> Use the `wimi` command to set up my desktop for coding: Xcode and Terminal side by side on workspace 1, Slack and Mail on workspace 2.
