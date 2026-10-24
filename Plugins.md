# Tessera plugin documentation

A plugin adds **widgets** to a project's workspace. Each widget is an HTML page running in an isolated iframe, and it talks to Tessera only through the `window.tessera` SDK. You write it in **JavaScript**, or in **Rust** compiled to WebAssembly ([Plugins in Rust](Plugins-in-Rust)): both run in the same sandbox with the same permissions.

No Node, no direct network, no access to Tessera's own UI: a plugin only sees what the SDK gives it, and only with the permissions the user granted. The one exception is [`ui.provider`](Plugin-Permissions#uiprovider), which runs outside the sandbox behind a danger warning.

## What a plugin can add

| Where | How |
| --- | --- |
| Widgets in the project workspace | [`contributes.widgets`](Plugin-Manifest) |
| Entries in the **Explorer right-click menu** and in other plugins' file menus (for example "Convert…" on `.nutexb` files) | [`contributes.fileActions`](Plugin-Manifest#file-actions) + the `ui.menus` permission + the `fileAction` event |
| A right-click menu in your widget that also shows other plugins' actions | [`tessera.ui.contextMenu`](Plugin-SDK#tesserauicontextmenuspec) |
| Buttons in the project titlebar, next to Export | [`contributes.titlebar`](Plugin-Manifest#titlebar-buttons) + the `titlebar` event |
| A modal that asks the user for options | [`tessera.ui.form`](Plugin-SDK#tesserauiformspec) |
| Files dragged from the Explorer onto your widget | the [`files.dropped`](Plugin-SDK) event |
| Translations of the manifest and your pages | [`locales/*.json`](Plugin-Manifest#translations) + [`tessera.i18n`](Plugin-SDK#translations) |
| Themes and settings | [`contributes.themes`](Plugin-Manifest), [`contributes.settings`](Plugin-Manifest#settings) |

The built-in [Textures plugin](https://github.com/CompagesWorks/Tessera/tree/main/apps/desktop/plugins/textures) uses a widget, a right-click action and a form: read it as a complete example.

## Contents

| Page | What's inside |
| --- | --- |
| [Your first plugin](Plugin-Getting-Started) | Create, load, iterate on and share a plugin step by step |
| [manifest.json](Plugin-Manifest) | Every field, its rules and its limits |
| [SDK](Plugin-SDK) | Every `window.tessera` method: parameters, return values, errors |
| [Plugins in Rust](Plugins-in-Rust) | The `tessera-plugin` crate, building to WebAssembly, the Rust example |
| [Packaging](Plugin-Packaging) | The `tessera-plugin` tool (new, build, check, pack) and the `.tessera-plugin` format |
| [Lifecycle and size](Plugin-Lifecycle) | When a widget reloads, how to survive it, and how to handle any panel size |
| [Permissions](Plugin-Permissions) | Every permission, its limits, and how users manage them |
| [Sandbox](Plugin-Sandbox) | What a widget page cannot do, and what to use instead |
| [Installation and integrity](Plugin-Installation) | Packages, verified copy, development link, updates |
| [Debugging](Plugin-Debugging) | The plugin lab and the WebView developer tools |
| [Troubleshooting](Plugin-Troubleshooting) | Common error messages and a pre-release checklist |

Full examples: [`examples/plugins/hello-counter`](https://github.com/CompagesWorks/Tessera/tree/main/examples/plugins/hello-counter) (JavaScript) and [`examples/plugins/hello-rust`](https://github.com/CompagesWorks/Tessera/tree/main/examples/plugins/hello-rust) (Rust, source in [`examples/rust/hello-rust`](https://github.com/CompagesWorks/Tessera/tree/main/examples/rust/hello-rust)).

## At a glance

Start from a template with the [`tessera-plugin` tool](Plugin-Packaging):

```bash
npm run plugin -- new my-plugin
```

```bash
npm run plugin -- new my-plugin --rust
```

A JavaScript plugin is one folder:

```
my-plugin/
  manifest.json     identity, permissions, widgets
  widget.html       the widget page
  widget.js         its script (no inline scripts)
  widget.css        its styles
```

```html
<script src="/__tessera/sdk.js"></script>
```

```js
await tessera.ready;
const state = await tessera.widget.getState();
await tessera.widget.setState({ ...state, open: true });
await tessera.ui.toast('success', 'Ready');
```

A Rust plugin adds a crate next to the plugin folder, compiled into `pkg/` by `tessera-plugin build`:

```rust
tessera_plugin::ready().await?;
let state: State = widget::get_state().await?;
widget::set_state(&State { open: true, ..state }).await?;
ui::toast(Toast::Success, "Ready").await?;
```

While you work, load the folder as a **Development link** (Plugins → **Load a folder**). To share it, pack it into one file that users install with Plugins → **Install a package**:

```bash
npm run plugin -- pack my-plugin
```

## Compatibility

This documentation covers the API of **Tessera 0.1**. The SDK has a single version: everything listed in [SDK](Plugin-SDK) is available as soon as `tessera.ready` resolves.

---
*Source: [docs/plugins/README.md](https://github.com/CompagesWorks/Tessera/blob/main/docs/plugins/README.md)*
