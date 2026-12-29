# Classical Menu

A category-based applications menu applet for the Cinnamon desktop. Inspired by the classic GNOME 2.x menu, it provides quick access to applications, Favorites, Places, and System entries.

**Applet UUID:** `classicalMenu@rootloewe`

## Features

- Browse installed applications by category.
- Independently show or hide the **Applications**, **Favorites**, **Places**, and **System** menu sections.
- Show or hide the search bar and place it at the top or bottom of the menu.
- Customize the panel icon and label.
- Set icon sizes for categories, applications, Favorites, Places, and System entries.
- Adjust the category width.
- Show recent files.
- Show or hide individual Places and add up to five custom paths.
- Open the Cinnamon Menu Editor from the applet’s context menu or settings.

For the best experience, add the applet to the top panel.

## Requirements

- Cinnamon **6.6 or later**
- A Linux desktop session running Cinnamon
- `cinnamon-menu-editor`, if you want to use the Menu Editor features

This applet uses Cinnamon’s JavaScript applet APIs and GJS libraries. It is intended for Cinnamon and is not designed for GNOME Shell.

## Installation

### Install for your user

1. Open a terminal in the directory containing the `classicalMenu@rootloewe` applet folder.
2. Copy the applet folder to Cinnamon’s local applets directory:

   ```bash
   mkdir -p ~/.local/share/cinnamon/applets
   cp -r classicalMenu@rootloewe ~/.local/share/cinnamon/applets/
   ```

3. Restart Cinnamon or log out and back in.
4. Open System Settings → Applets.
5. Find Classical Menu and add it to a panel.
6. The installed applet directory should be:

```text
~/.local/share/cinnamon/applets/classicalMenu@rootloewe/
```

## Configuration

Open the applet’s settings from Cinnamon’s Applets settings or the applet’s context menu. Settings are organized into **Appearance**, **Applications**, **Favorites**, **Places**, and **System** pages.

### Menu and panel

On the **Appearance** page, you can independently show or hide the **Applications**, **Favorites**, **Places**, and **System** menu sections. You can also configure the search bar, choose its position, and set the category width.

Enable **Use a custom icon and label** to set a custom panel icon and label.

### Applications, Favorites, and System

Set the icon size for each section on its corresponding settings page. On the **Applications** page, you can also configure whether recent files are shown.

## Places
On the Places page, show or hide individual locations, including Home, Desktop, Documents, Downloads, Music, Pictures, and Videos. Enable Custom place to add up to five custom absolute paths.

| Setting | Default | Description |
| --- | ---: | --- |
| `category-width` | 80 px | Category width |
| `category-icon-size` | 16 px | Category icon size |
| `application-icon-size` | 24 px | Application icon size |
| `favorites-icon-size` | 16 px | Favorites icon size |
| `places-icon-size` | 16 px | Places icon size |
| `system-icon-size` | 16 px | System icon size |


The Menu Editor can be launched in either of these ways:

- Right-click the applet and choose **Edit menu**.
- Open the applet settings and use the button in the **Menu Editor** section.

Both actions require `cinnamon-menu-editor` to be installed and available in your Cinnamon session.


## Development

The applet is written in JavaScript and uses Cinnamon applet interfaces and GJS imports, including:

- `imports.ui.applet`
- `imports.ui.popupMenu`
- `imports.ui.settings`
- `imports.ui.main`
- `imports.misc.util`
- GI modules such as `St`, `Clutter`, `Gio`, `GLib`, `Gtk`, and `CMenu`

Applet settings are defined in `settings-schema.json`. When changing the settings layout, make sure that each page references valid section IDs and that each section references valid setting keys.

The Menu Editor button is a setting key. It should be included in the `menu-editor-section`, not listed as a section itself.

## Troubleshooting

### The settings window does not open

Check `settings-schema.json` for valid JSON. Also verify that:

- Every section ID listed by a page exists in the layout.
- Every key listed by a section exists in the settings schema.
- The **Applications** page references `menu-editor-section`, not `menu-editor-button`.

### The Menu Editor does not launch

Check that `cinnamon-menu-editor` is installed and can be launched in your Cinnamon session.

### The applet does not appear

Confirm that the installed directory is named exactly `classicalMenu@rootloewe`. Then restart Cinnamon and check the Cinnamon logs for applet errors.

## License

Add the project’s license here and include the corresponding `LICENSE` file in the repository.

