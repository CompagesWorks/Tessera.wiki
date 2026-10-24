# Installing Tessera

Tessera runs on **Windows 10 and 11 (64-bit)**.

1. Download `Tessera_x.y.z_x64-setup.exe` from the [releases page](https://github.com/CompagesWorks/Tessera/releases).
2. Run it and follow the installer.
3. Start **Tessera** from the Start menu.

### "Windows protected your PC"

The installer is not code-signed yet, so Windows SmartScreen may warn you the first time. Click **More info**, then **Run anyway**. Only do this for an installer you downloaded from the official releases page.

## First launch

On the very first launch, Tessera shows a welcome screen where you can:

- pick the language (English or Français),
- optionally set your **Ryujinx** folder and your **SD card mods** folder, used to test mods,
- create your first project, or skip.

Everything can be changed later in **Settings**. You can show the welcome screen again from **Settings › About**.

## Updates

Tessera checks for updates on startup (turn it off in **Settings › About**). You can also check manually from the same place.

## Building from source

Requires Node 22.12+ and Rust 1.90+.

```bash
npm install
npm run dev
```

`npm run build` produces the Windows installer in `apps/desktop/src-tauri/target/release/bundle/nsis/`.
