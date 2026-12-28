<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/licorice-lockup-stacked-dark.svg">
    <img src="images/licorice-lockup-stacked.svg" width="320" alt="Licorice Plugins">
  </picture>
</p>

<p align="center"><strong>vibeslop plugins I made for denialwm for general purposes/ricing</strong></p>

<p align="center">
  <a href="#plugins">Plugins</a> ·
  <a href="#install">Install</a> ·
  <a href="#support">Support</a> ·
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

| Plugin | What it does |
|---|---|
| [Default Apps for Denial](https://github.com/licorice-plugins/licorice_default_apps) | Default applications in one place: browser, file manager, viewers and players, plus the open/save dialog. |
| [Launcher+ for Denial](https://github.com/licorice-plugins/licorice_launcher_plus) | A new app launcher: a big app grid or a short Rofi-style list, with favorites and settings inside. Replaces the standard launcher. |
| [Window Gaps for Denial](https://github.com/licorice-plugins/licorice_gaps) | A configurable shortcut opens a central glass panel to adjust spacing from 0 to 64 px. Super+G is recommended; configure it in Denial Settings → Shortcuts. Off restores your previous spacing. |
| [Workspaces for Denial](https://github.com/licorice-plugins/licorice_workspaces) | A panel to see and switch workspaces, add one (up to 9) or remove the last one when it is empty. Shortcuts are set in Settings → Workspaces. |
| [Nook Bar for Denial](https://github.com/licorice-plugins/licorice_nook_bar) | A sidebar from the left edge: system controls, notifications, media with opt-in lyrics, calendar, tasks and timers, screenshots and screen recording. |
| [Flex Bar for Denial](https://github.com/licorice-plugins/licorice_flexbar) | Configurable bars on any side of the screen, a media panel with ropes that move with the sound, and a task manager. Colors and glass follow your theme. Replaces the standard top bar. |
| [Desktop Settings for Denial](https://github.com/licorice-plugins/licorice_desktop_settings) | A separate Settings app with a desktop layout, a phone view and a free accent colour picker. It is an app, not a one-line plugin: build and install it as its README says. |

Each plugin lives in its own repository, with the package at the root. The
repository is named after its package, the name that commands and shortcuts
use. If you installed a plugin while its package still started with `denial_`,
the upgrade section of its README has the command to move to the new one. Each
README also covers what the plugin changes on your system and how to undo it.

## Screenshots

Real captures. Click one to open its repository.

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/licorice-plugins/licorice_default_apps"><img src="images/denial_default_apps-default-apps.png" alt="Default Apps: Default applications in one place"></a><br><strong>Default Apps</strong><br>Default applications in one place</td>
<td width="50%" valign="top"><a href="https://github.com/licorice-plugins/licorice_launcher_plus"><img src="images/denial_launcher_plus-app-grid.png" alt="Launcher+: The App grid, with search, tabs and suggested apps"></a><br><strong>Launcher+</strong><br>The App grid, with search, tabs and suggested apps</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/licorice-plugins/licorice_workspaces"><img src="images/denial_workspaces-settings.png" alt="Workspaces: Its settings page, with the three shortcuts"></a><br><strong>Workspaces</strong><br>Its settings page, with the three shortcuts</td>
<td width="50%" valign="top"><a href="https://github.com/licorice-plugins/licorice_nook_bar"><img src="images/denial-nook-bar-first-page.png" width="280" alt="Nook Bar for Denial: The first page of the sidebar"></a><br><strong>Nook Bar for Denial</strong><br>The first page of the sidebar</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/licorice-plugins/licorice_flexbar"><img src="images/denial_flexbar-settings.png" alt="Flex Bar: Its settings page: style, background and shapes"></a><br><strong>Flex Bar</strong><br>Its settings page: style, background and shapes</td>
<td width="50%" valign="top"><a href="https://github.com/licorice-plugins/licorice_desktop_settings"><img src="images/denial_desktop_settings-quick.png" alt="Desktop Settings for Denial: The Quick page"></a><br><strong>Desktop Settings for Denial</strong><br>The Quick page</td>
</tr>
</table>

## Official Denial plugins (upstream)

These come from the Denial project itself, not from this organization. They
live in [denialwm/denial-plugins](https://github.com/denialwm/denial-plugins):
`denial_taskbar`, `denial_window_frames`, `denial_heat_glow`, `denial_sums`,
`denial_mic_switch`, `denial_day_progress`, `denial_focus_timer` and
`denial_floating_apps`. Their code, issues and docs are maintained there.

## Install

From a terminal, with Denial running, one line installs a plugin and applies
it:

```sh
denial-plugins add https://github.com/licorice-plugins/licorice_default_apps.git && denial-plugins apply
```

Use the same line with another plugin's repository URL from the table above.
An official Denial plugin from the catalog is added by name:

```sh
denial-plugins add denial_taskbar && denial-plugins apply
```

`--path` is never needed here, since every package sits at the root of its
repository. `denial-plugins remove <package> && denial-plugins apply` takes a
plugin out again, and `denial-plugins undo` goes back to the plugins that ran
before.

## Support

If you want to help me make more things, keep the plugins updated and fix
bugs, the only way is helping me with the tokens :P

**USDT on TRON (TRC20)**

```text
TYtT99y22jHUGT54Tfe11yzdqaQKxtHYh9
```

Send only USDT on the TRON network to this address.

## Where to go

| You want to | Go to |
|---|---|
| Report a problem with a plugin from this organization | The **Issues** tab of that plugin's repository |
| Suggest a new plugin | [Plugin ideas](https://github.com/licorice-plugins/.github/issues/new?template=plugin_idea.yml) |
| Report something wrong in Denial itself | [Denial issues](https://github.com/denialwm/denial/issues) |
| Write your own plugin | [Plugin development guide](https://github.com/denialwm/denial-plugins/blob/main/docs/DEVELOPMENT.md) |

<p align="center"><sub>Licorice Plugins is not affiliated with the Denial project.
Denial™ and the Denial logo are trademarks of Doctor Logix.
<a href="https://github.com/denialwm/denial/blob/main/TRADEMARKS.md">Trademark policy</a>.
Plugins here are GPL-3.0-only; see each repository LICENSE.</sub></p>
