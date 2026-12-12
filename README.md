## logseq-copy-code-plugin
> If you find this plugin – or any of my other [Logseq plugins](https://github.com/vyleung?tab=repositories&q=logseq&type=source) – useful and would like to support me, you can [buy me a coffee](https://www.buymeacoffee.com/vyleung) 🙂

## This fork

Fork of [vyleung/logseq-copy-code-plugin](https://github.com/vyleung/logseq-copy-code-plugin) (MIT), pinned at upstream `v.1.2.0` / commit `7e14605`. The source is unchanged — this fork exists to host a reviewed, ready-to-install package.

**Download:** [logseq-copy-code-plugin-v.1.2.0.zip](https://github.com/hermine2k/logseq-copy-code-plugin/releases/latest)

**Install:** unzip → Logseq `Esc t s` → Advanced → enable `Developer mode` → `Esc t p` → **Load unpacked plugin** → pick the unzipped `logseq-copy-code-plugin` folder (the one containing `package.json`).

**Review notes:** no network requests, no `eval`, no `fetch`/XHR/WebSocket, no external URLs; Logseq API use limited to `provideUI`/`provideStyle`/`provideModel`/`useSettingsSchema`/`ready`/`beforeunload`. All 201 dependencies resolve from `registry.npmjs.org` with integrity hashes. The published bundle is byte-identical to the upstream `v.1.2.0` release artifact (SHA-256 `a04161e16085f61ad31275d0dccbcc23e4657ca07ef63d1e20a348fdce676e80`).

🚨 If the plugin doesn't work properly after installing or updating, please refresh Logseq before opening an issue

## Features
### Copy code from code blocks
- The position of the copy code icon can be configured in the [settings](#settings)
#### Demo
![logseq-copy-code-plugin main demo](screenshots/logseq_copy_code_main_demo.gif)

### Copy inline code
#### Demo
![logseq-copy-code-plugin inline code demo](screenshots/logseq_copy_code_inline_code_demo.gif)

## Installation
### Preparation
1. Click the 3 dots in the righthand corner → `Settings` → `Advanced` → Enable `Developer mode` and `Plug-in system`
2. Click the 3 dots in the righthand corner → `Plugins` – OR – Use keyboard shortcut `Esc t p`

### Load plugin via the marketplace (recommended)
1. Click the 3 dots in the righthand corner → `Plugins` – OR – Use keyboard shortcut `Esc t p`
2. Go to the `Marketplace` tab and search for `Copy Code` → Click `Install`

### Load plugin manually
1. Download the [latest release](https://github.com/vyleung/logseq-copy-code-plugin/releases) of the plugin (e.g logseq-copy-code-plugin-v.1.0.0.zip) from Github
2. Unzip the file
3. Navigate to plugins (Click the 3 dots → `Plugins` – OR – Use keyboard shortcut `Esc t p`) → `Load unpacked plugin` → Select the folder of the unzipped file

#### Settings
- Each time you make changes to the plugin settings, please reload the plugin to ensure that all settings are updated  
![logseq-copy-code-plugin settings](screenshots/logseq_copy_code_settings.png)

## License
MIT

## Credits
- Plugin Marketplace Icon: <a href="https://www.flaticon.com/free-icons/seo-and-web" title="seo and web icons">SEO and web icons created by kerismaker - Flaticon</a>
- Plugin concept inspired by the [Obsidian Code Block Copy plugin](https://github.com/jdbrice/obsidian-code-block-copy)
