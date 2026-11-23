<h1 align="center">Quixlend</h1>

<p align="center">
  Browse your Megascans library and bring assets into Blender in one click.
</p>

<p align="center">
  <img alt="Blender 5.2+" src="https://img.shields.io/badge/Blender-5.2%2B-orange?logo=blender&logoColor=white">
  <img alt="Megascans" src="https://img.shields.io/badge/-Megascans-8dc63f?labelColor=555555&logo=data:image/svg%2bxml;base64,PHN2ZyBjbGlwLXJ1bGU9ImV2ZW5vZGQiIGZpbGwtcnVsZT0iZXZlbm9kZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIgc3Ryb2tlLW1pdGVybGltaXQ9IjIiIHZpZXdCb3g9IjExMCAzMCAzNDAgMzQwIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPjxwYXRoIGZpbGw9IiNmZmYiIGQ9Im0xMS40MiAyMy41djMzbDI4LjU4IDE2LjUgMTQuMjktOC4yNSAxNC4yOSA4LjI1di0xNi41bC0xNC4yOS04LjI1LTE0LjI5IDguMjUtMTQuMjktOC4yNXYtMTYuNWwxNC4yOS04LjI1IDE0LjI5IDguMjV2MTYuNWwxNC4yOS04LjI1di0xNi41bC0yOC41OC0xNi41eiIgZmlsbC1ydWxlPSJub256ZXJvIiB0cmFuc2Zvcm09Im1hdHJpeCg0LjA5MDkxIDAgMCA0LjA5MDkxIDExNi4zNjQgMzYuMzYzNikiLz48L3N2Zz4%3D">
  <img alt="License: GPL-3.0-or-later" src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue">
</p>

An unofficial Blender add-on that talks directly to Quixel. It doesn't steal or bypass anything: it only lets you download the assets that are already in your own Megascans library. You still need a Quixel account.

It's tiny: **under 200 KB**, where the Bridge app is 600 MB+.

<p align="center">
  <img src="docs/images/sidebar.png" alt="Quixlend sidebar in the 3D Viewport" width="720">
</p>

## Features

### Download and import in a click

Search the catalog from the 3D Viewport sidebar, download an asset, then import it or drag it into the scene.

<p align="center">
  <img src="docs/images/demo.gif" alt="Downloading and importing an asset" width="720">
</p>

### Multiple resolutions per asset

<table>
<tr>
<td valign="top">

Every asset can be fetched at **1K, 2K, 4K or 8K**. Pick the resolution on the card, and download several resolutions of the same asset side by side.

The details popup lists every resolution on disk with its size, and lets you delete the ones you no longer need.

</td>
<td width="300" valign="top">

<img src="docs/images/details.png" alt="Asset details with several downloaded resolutions">

</td>
</tr>
</table>

### Automatically in the Asset Browser

Downloaded assets are added to a Megascans asset library for you, with thumbnails, ready to use from Blender's Asset Browser.

<p align="center">
  <img src="docs/images/asset-browser.png" alt="Megascans library in the Asset Browser" width="720">
</p>

### And more

- **Anti-Tiling**: attach an Anti-Tiling node group to surfaces so textures don't visibly repeat (on by default, optional).
- **Color Variation**: a node group you can add to a material from the Shader Editor panel.
- **Atlases**: leaf, debris and other cut-out sheets import as a real-size plane that stands on the ground, with an alpha-clipped material, instead of replacing an object's material.
- **Decals**: pick **Decals** in the type dropdown to browse only decals (online, or just the ones you have downloaded). They drop as a projection box (an Empty cube) at real size, facing the surface you drop it on. Move, rotate, scale or copy the box freely: the decal follows it onto any mesh it overlaps, and clears off meshes it leaves. Delete the box and its traces go too.
- **Tidy scenes**: optionally place each asset in its own sub-collection.

## Installation

Requires Blender 5.2 or newer and a Quixel account with the assets in your library.

### Drag and drop

**Drag this link into Blender** (adds the repository and installs Quixlend):

[Quixlend: drag me into Blender](https://github.com/notenderdreams/Quixlend/releases/latest/download/quixlend.zip?repository=https%3A%2F%2Fgithub.com%2Fnotenderdreams%2FQuixlend%2Freleases%2Flatest%2Fdownload%2Findex.json&blender_version_min=5.2.0)

### Add the repository

In Blender: **Edit → Preferences → Get Extensions → Repositories → `+` → Add Remote Repository**, then paste:

```
https://github.com/notenderdreams/Quixlend/releases/latest/download/index.json
```

Search for **Quixlend** under Get Extensions and install it.

### Install from disk

Download the zip from [Releases](https://github.com/notenderdreams/Quixlend/releases), then **Preferences → Add-ons → Install from Disk** and pick it. This install won't receive updates.

### First run

Enable **Quixlend**, sign in to your Quixel account in the add-on preferences, and open the **Quixlend** tab in the 3D Viewport sidebar.

## Disclaimer

Quixlend is an independent project, not affiliated with or endorsed by Quixel or Epic Games. It only downloads assets your account already owns. Megascans content stays under its own license terms.

## Copyright

Copyright © 2026 Nahian (notenderdreams).

Quixlend is licensed under the [GNU General Public License v3.0 or later](LICENSE) (`GPL-3.0-or-later`), the same family of license as Blender.

Quixel and Megascans content is **not** covered by this license. It has its own license terms from Quixel / Epic Games.
