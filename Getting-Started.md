# Getting started

## Projects

A project is one mod. From the **Projects** page you can:

- **New**: create an empty project,
- **From GameBanana**: start from a mod published on GameBanana,
- **Import**: add an existing mod folder.

Projects can be tagged, sorted into collections and backed up.

## Workspace and widgets

Opening a project shows its **workspace**. A workspace is made of panels, and each panel holds one or more **widgets** (tools).

- In an empty panel, click **Add a widget**.
- In edit mode, drag a widget from the **Widgets** drawer onto a panel: drop on an **edge** to split, in the **center** to add a tab. Click a widget to add it quickly.
- Create several workspace tabs per project (for example *Skin*, *Audio*, *Stage*), each with its own layout.

Built-in widgets include the **Explorer** (project files), **Preview**, **Notes**, **Backups** and **Project info**. Every other tool is a plugin: see [Built-in tools](Built-in-Tools).

## Working with game files

1. Add **ARC Explorer** to your workspace and pick your `data.arc` once.
2. Find the files you want (there is a search bar) and **Extract** them: they land in the project's `extracted` folder.
3. Open them with the matching tool: models in **Models**, params in **PRC**, texts in **MSBT**, audio in **NUS3AUDIO**, textures in **Textures**…

Files can be dragged from the Explorer onto a widget, and the Explorer right-click menu shows the actions plugins add (for example converting a texture, or adding a file to the mod's ARCropolis `config.json`).

## Testing your mod

Set your folders in **Settings › Game**:

- **Ryujinx** folder, and optionally *launch the emulator after deploying*,
- **SD card mods** folder for real hardware.

Then use **Deploy** in the project titlebar: it exports the project and copies the mod where the game will load it. **Export** builds the mod without copying it anywhere.

## GameBanana

Connect your GameBanana account in **Settings › Accounts** to see your mods, their stats, comments and replies on the **GameBanana** page. A member link is enough to read; signing in with your password lets you reply and use stamps.

## Plugins

The **Plugins** page lists installed plugins: turn them on or off, review and change their permissions, see what they did, and install new ones from the marketplace, a `.tessera-plugin` package or a folder. See [Plugin installation](Plugin-Installation).
