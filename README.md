<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/moon-leaf-logo-white.svg">
    <img src="logo/moon-leaf-logo-black.svg" alt="MoonUi logo" width="120">
  </picture>
</p>

<h1 align="center">MoonUi</h1>

<p align="center"><sub>beta · by Syntax</sub></p>

<p align="center">
  <b>build game UI without leaving the viewport</b>
  <br>
  one dark panel next to your selection, every edit a single <kbd>Ctrl</kbd>+<kbd>Z</kbd> step
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.8.31--beta-7e43ff?style=for-the-badge" alt="version 3.8.31-beta">
  <img src="https://img.shields.io/badge/Roblox_Studio-plugin-17102a?style=for-the-badge" alt="Roblox Studio plugin">
  <img src="https://img.shields.io/badge/custom_icons-258-ec4899?style=for-the-badge" alt="258 custom icons">
  <img src="https://img.shields.io/badge/Material_Symbols-3%2C145-c026d3?style=for-the-badge" alt="3,145 Material Symbols">
</p>

<p align="center">
  <a href="#screenshots">screenshots</a> ·
  <a href="#inside-the-beta">inside the beta</a> ·
  <a href="#the-icon-library">icon library</a> ·
  <a href="#install">install</a> ·
  <a href="#shortcuts">shortcuts</a> ·
  <a href="#settings-and-feedback">settings</a> ·
  <a href="#limits">limits</a>
</p>

MoonUi puts the everyday UI work in one place. insert a ready-made screen, search an icon, fix the anchor, nudge the position, and keep going, without digging through Explorer for every small change.

> [!NOTE]
> this is the **beta**, so it keeps the basics and leaves the rest out on purpose. what you see in the panel is what works, nothing sits behind a locked notice.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>☾ &nbsp;around your element, never over it</h3>
      select a frame and the floating editor follows it, a small bar with pinned tools and a properties panel that sit beside the element so you can still see what you are editing. clear the selection and the whole thing goes away.
    </td>
    <td width="50%" valign="top">
      <h3>✦ &nbsp;everything updates live</h3>
      position, size, anchor, rotation and the rest stay in sync as the object changes in Studio, and the panel scales with its dock the way a Studio panel should.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>✦ &nbsp;one undo per edit</h3>
      inserts, applies and fixes each land as a single waypoint, so one <kbd>Ctrl</kbd>+<kbd>Z</kbd> takes back exactly the thing you just did.
    </td>
    <td width="50%" valign="top">
      <h3>☾ &nbsp;dark, quiet, out of the way</h3>
      a dark glass panel with a violet accent, swipe between tabs, a short loading splash, and settings for accent, surface, density and motion that persist between sessions.
    </td>
  </tr>
</table>

## a minute with MoonUi

| | |
|---|---|
| **1 · pick** | select any frame, button or image in the viewport. the floating editor appears around it, never over it |
| **2 · change** | search an icon by the word you would say out loud, swap it in, nudge, anchor, rename in a batch |
| **3 · done** | every change is one undo step, and clearing the selection makes the editor disappear |

<p align="center"><img src="logo/divider.svg" alt="" width="100%"></p>

## screenshots

<p align="center"><img src="screenshots/showcase-wide.svg" alt="MoonUi floating editor, custom icons and color picker in Studio" width="100%"></p>

<p align="center"><img src="screenshots/showcase-panel.svg" alt="MoonUi panel Create Assets Tools and natural icons" width="100%"></p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="screenshots/floating-editor.svg" alt="MoonUi floating editor around a frame" width="100%"><br><sub>around your element, never over it</sub></td>
    <td width="50%" valign="top"><img src="screenshots/icons-custom.svg" alt="MoonUi custom icons" width="100%"><br><sub>custom icons</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="screenshots/color-picker.svg" alt="MoonUi color picker" width="100%"><br><sub>color picker</sub></td>
    <td width="50%" valign="top"><img src="screenshots/icons-natural.svg" alt="MoonUi natural icons" width="100%"><br><sub>natural icons</sub></td>
  </tr>
</table>

<p align="center"><img src="logo/divider.svg" alt="" width="100%"></p>

## inside the beta

| tab | what lives there | reach for it when |
|---|---|---|
| **Create** | starter packs, buttons, cards, currency rows, halftone effects you can drop over a frame and remove in one undo step | you need a screen started, not a blank frame |
| **Assets** | the icon library, insert options and the color palette | a button needs a glyph, or an image needs swapping |
| **Tools** | batch rename, stroke, shadow, corner radius, snap, nudge, scale conversion and the other small fixes | the layout is almost right and one thing is off |
| **Props** | live editing of the selected object, position, size, anchor point, rotation, layout order, zindex, visibility | you are tuning numbers and want them to move as you type |

## the icon library

**3,145 Material Symbols** in Round and Regular, searchable with game words, so `coins`, `quest` or `sword` find the right glyph even when the official name is something else. pick a tile, then insert it or apply it to the image you already have selected.

on top of that, **258 custom game icons** ship inside the plugin as Open Use images:

| shelf | what is on it |
|---|---|
| **game icons** | 169 icons, currency, weapons, warnings and the everyday game set |
| **Food** | 18 icons, apple to wheat |
| **Materials** | 20 icons, ingots, ores, stone and fabric |
| **Halloween** | 11 icons, pumpkin, ghost, coffin and friends |
| **Christmas** | 18 icons, tree, elf, gingerbread, snow |
| **Valentine** | 12 icons, hearts in every state |
| **Events** | 10 icons, disco ball, calendar, ribbon and more |

<p align="center"><img src="logo/divider.svg" alt="" width="100%"></p>

## install

| step | do this |
|---|---|
| **1** | in Studio, open the **Plugins** tab and choose **Plugins Folder** |
| **2** | copy `MoonUi.rbxm` into that folder, deleting any older copy of the plugin there first so Studio does not load it twice |
| **3** | restart Studio and press the **MoonUi** toolbar button |

> [!TIP]
> to uninstall, delete the file from the Plugins Folder and restart Studio. MoonUi writes nothing into your place except the UI you insert.

## shortcuts

| keys | does |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>P</kbd> | command palette |
| <kbd>Ctrl</kbd>+<kbd>K</kbd> | icon search |
| <kbd>Ctrl</kbd>+<kbd>1</kbd> … <kbd>Ctrl</kbd>+<kbd>4</kbd> | Create, Assets, Tools, Props |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> | floating editor |
| <kbd>Ctrl</kbd>+<kbd>,</kbd> | settings |
| <kbd>Alt</kbd>+<kbd>←</kbd><kbd>↑</kbd><kbd>↓</kbd><kbd>→</kbd> | nudge the selection |

## settings and feedback

accent, surface, density and motion live in Settings and persist between sessions. the remote catalog toggle there controls the optional catalog read, on or off, nothing else to configure.

beta feedback sits on the same page, **what is good** and **what is not**, saved locally as a draft you can copy and share. MoonUi sends nothing anywhere on its own.

<p align="center"><img src="logo/divider.svg" alt="" width="100%"></p>

## limits

> [!IMPORTANT]
> the beta is a smaller build, not the full plugin with pieces locked away. some icon artwork is referenced through existing public Roblox uploads, so an icon can break if its uploader removes it. the custom icons and halftones ship as Open Use images, so they render on any account.

## license

MoonUi is by **Syntax**, all rights reserved, see [LICENSE](LICENSE). third-party material keeps its own license, see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

<p align="center"><img src="logo/divider.svg" alt="" width="100%"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/moon-leaf-logo-white.svg">
    <img src="logo/moon-leaf-logo-black.svg" alt="MoonUi logo" width="40">
  </picture>
  <br>
  <sub><b>MoonUi</b> · beta · by Syntax</sub>
</p>
