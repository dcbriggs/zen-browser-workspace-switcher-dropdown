# Zen Browser Workspace Switcher Dropdown

A [Zen Browser](https://zen-browser.app) mod that replaces the cramped row of workspace icons at the bottom of the sidebar with a single active-space button that expands into a list on hover.

<img width="267" height="232" alt="before-dropdown-mod" src="https://github.com/user-attachments/assets/1669a768-a4e9-4663-bdb3-d24f716d4676" />
</br></br>

<img width="239" height="87" alt="after-dropdown-mod-closed" src="https://github.com/user-attachments/assets/8f04da27-555e-4fe4-a22f-343515ff1cb9" />

<img width="229" height="290" alt="after-dropddown-mod-open" src="https://github.com/user-attachments/assets/88cc013f-fe0f-4917-b354-7048cca06d39" />




## What it does

- **Collapsed:** only the active workspace is shown, with its emoji and name.
- **On hover:** every workspace appears in a vertical list above it, each with its emoji and name.
- **Scales with more spaces:** icons never shrink to fit, so it looks the same at 5 workspaces or 15.

Zen normally shrinks the workspace icons once they run out of room, and past a certain point it hides inactive icons behind small dots until you hover each one. This mod replaces that behavior.



## Compatibility

Last tested on **Zen 1.24** on Linux.

This mod is pure CSS, but it overrides Zen's own workspace styling, so a Zen update can break it.

## Installation

There are two ways to install it. **Sine is recommended**: it installs straight from this repo and picks up updates on its own. The classic method works without any extra tools.

### Option A: with Sine (recommended)

[Sine](https://github.com/CosmoCreeper/Sine) is a community mod manager for Zen.

1. Install Sine if you haven't already, following its instructions.
2. In Zen, open **Settings → Sine Mods**.
3. In the box below the marketplace, enter:
   ```
   dcbriggs/zen-browser-workspace-switcher-dropdown
   ```
   and install it. Restart Zen if Sine asks you to.

If you previously installed this mod the classic way, remove that copy first so the styles don't apply twice.

### Option B: as a classic Zen mod

You can't publish new mods to the Zen Mods store right now, so this method installs it by hand as a local mod.

1. **Find your profile folder.** Open `about:support` and click **Open Folder** next to *Profile Folder*. If you use the Flatpak build, it is under `~/.var/app/app.zen_browser.zen/.zen/`.
2. **Close Zen completely.** Zen rewrites `zen-themes.json` while it's running.
3. **Create the mod folder.** Create this folder inside your profile:
   ```
   chrome/zen-themes/18ab34db-0d6d-4126-bbd1-06e9eae4b864
   ```
4. **Copy the mod in.** Copy `chrome.css` from this repo into the folder you just created.
5. **Back up `zen-themes.json`** in your profile folder. If Zen finds invalid JSON in this file, it resets it to empty, which removes all your installed mods.
6. **Register the mod.** Add the entry from [`zen-themes-entry.json`](zen-themes-entry.json) at the root of this repo to the top-level object in `zen-themes.json`. With `jq`:
   ```bash
   cp zen-themes.json zen-themes.json.bak
   jq --slurpfile entry /path/to/zen-themes-entry.json '. + $entry[0]' \
     zen-themes.json.bak > zen-themes.json
   ```
   Then check the result with `jq . zen-themes.json`. If it prints the file without an error, the JSON is valid.
7. **Start Zen**, open **Settings → Zen Mods**, and **toggle Workspace Dropdown off and then on again.**

   This step is required. On startup, Zen loads a previously generated stylesheet (`chrome/zen-themes.css`) rather than rebuilding it, so a hand-installed mod is not applied until something triggers a rebuild. Toggling the mod does that.

**Updating:** classic installs don't update automatically. To update, copy the new `chrome.css` over the old one and toggle the mod off and on again.

## Uninstalling

- **Sine:** remove it from **Settings → Sine Mods**.
- **Classic:** remove it from **Settings → Zen Mods**. This deletes the mod's folder from your profile.

## License

[MIT](LICENSE)
