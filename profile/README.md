<p align="center"><strong>denialwm-extras</strong></p>

<p align="center"><strong>vibeslop plugins I made for denialwm for general purposes/ricing</strong></p>

<p align="center">
  <a href="#plugins">Plugins</a> ·
  <a href="#install">Install</a> ·
  <a href="https://github.com/denialwm/denial">Denial</a> ·
  <a href="https://github.com/denialwm/denial-plugins/blob/main/docs/DEVELOPMENT.md">Write a plugin</a>
</p>

Shell plugins for [Denial](https://github.com/denialwm/denial), the
Flutter-native Wayland compositor. Each plugin is its own Dart package that
plugs into the shell through the Denial SDK. Pick the ones you want, apply,
and Denial rebuilds its shell with them. Nothing is enabled until you choose it.

## How it fits together

```mermaid
flowchart TB
    plugin["<b>Plugin</b><br/>Dart / Flutter package<br/>in its own repo or denialwm/denial-plugins"]
    sdk["<b>Denial SDK contracts</b><br/>ShellSettingsPage · ShellAction · ShellSurface<br/>ShellQuickTile · ShellLauncherSource · ShellWindowRules · …"]
    manager["<b>denial-plugins</b><br/>checks the contracts and compiles<br/>your selection ahead of time (AOT)"]
    shell["<b>Denial shell</b><br/>one compiled shell with every plugin you picked"]

    plugin -->|"@Provides(...)"| sdk
    sdk --> manager
    manager -->|"apply"| shell
```

## Plugins

<table>
<tr>
<td width="33%" valign="top">

### Default applications
`denial_default_apps` · **new**

Default applications in one place: browser, file manager, viewers and players, plus the open/save dialog.

[Source](https://github.com/denialwm-extras/denial_default_apps)

</td>
<td width="33%" valign="top">

### Taskbar
`denial_taskbar`

Bottom taskbar, application groups and previews, pins, tray, clock, and Show Desktop.

[Upstream](https://github.com/denialwm/denial-plugins/tree/main/plugins/denial_taskbar)

</td>
<td width="33%" valign="top">

### Window frames
`denial_window_frames`

Windows-style window frames: title bar with icon and title, minimize, maximize and close buttons.

[Upstream](https://github.com/denialwm/denial-plugins/tree/main/plugins/denial_window_frames)

</td>
</tr>
<tr>
<td width="33%" valign="top">

### Heat glow
`denial_heat_glow`

Mostly an example of a quick settings tile, but still cool: the phone's lights take the colour of its heat.

[Upstream](https://github.com/denialwm/denial-plugins/tree/main/plugins/denial_heat_glow)

</td>
<td width="33%" valign="top">

### Sums
`denial_sums`

An example of launcher search results. Type a sum and press Enter to copy the answer.

[Upstream](https://github.com/denialwm/denial-plugins/tree/main/plugins/denial_sums)

</td>
<td width="33%" valign="top">

### Microphone switch
`denial_mic_switch`

An example of a quick settings tile. It names the app that uses the microphone and mutes it.

[Upstream](https://github.com/denialwm/denial-plugins/tree/main/plugins/denial_mic_switch)

</td>
</tr>
<tr>
<td width="33%" valign="top">

### Day progress
`denial_day_progress`

An example of a lock screen widget with its own setting. It shows how much of the day, week or year is over.

[Upstream](https://github.com/denialwm/denial-plugins/tree/main/plugins/denial_day_progress)

</td>
<td width="33%" valign="top">

### Focus timer
`denial_focus_timer`

An example of one plugin in several places. A focus timer in the phone's quick settings and the desktop's dashboard.

[Upstream](https://github.com/denialwm/denial-plugins/tree/main/plugins/denial_focus_timer)

</td>
<td width="33%" valign="top">

### Floating apps
`denial_floating_apps`

An example of window rules. Apps you name in Settings open floating, outside the tiling layouts.

[Upstream](https://github.com/denialwm/denial-plugins/tree/main/plugins/denial_floating_apps)

</td>
</tr>
</table>

## Install

From a terminal, with Denial running, one line installs the plugin and applies
it:

```sh
denial-plugins add https://github.com/denialwm-extras/denial_default_apps.git && denial-plugins apply
```

Then open **Settings -> Plugins -> Default applications**.

Every plugin here is a single Dart package at the root of its own Git
repository, so `--path` is not needed. To install a plugin that lives in a
subfolder of a bigger repository, pass its path; for example, a plugin from
[denialwm/denial-plugins](https://github.com/denialwm/denial-plugins):

```sh
denial-plugins --path plugins/denial_taskbar add https://github.com/denialwm/denial-plugins.git
denial-plugins apply
```

`denial-plugins undo` goes back to the plugins that ran before.

## Where to go

| You want to | Go to |
|---|---|
| Report a problem with a plugin from this organization | [Issues](https://github.com/denialwm-extras/denial_default_apps/issues) |
| Report something wrong in Denial itself | [Denial issues](https://github.com/denialwm/denial/issues) |
| Write your own plugin | [Plugin development guide](https://github.com/denialwm/denial-plugins/blob/main/docs/DEVELOPMENT.md) |

<p align="center"><sub>denialwm-extras is not affiliated with the Denial project.
Denial™ and the Denial logo are trademarks of Doctor Logix.
<a href="https://github.com/denialwm/denial/blob/main/TRADEMARKS.md">Trademark policy</a>.
Plugins here are GPL-3.0; see each repository LICENSE.</sub></p>
