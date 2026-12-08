# Classical Menu

A category-based applications menu applet for the Cinnamon desktop. Inspired by the classic GNOME 2.x menu, it groups installed applications by category and provides quick access to Favorites, Places, and System entries.

For the best experience, add the applet to the top panel.

**Applet UUID:** `classicalMenu@rootloewe`

## Features

- Browse installed applications by category.
- Access Favorites, Places, and System entries from the menu.
- Adjust category and application icon sizes in the applet settings.
- Open the Cinnamon Menu Editor from the applet’s right-click context menu or its settings page.
- Customize which menu sections are shown and configure their icon sizes.

## Requirements

- Cinnamon **6.6 or later**.
- `cinnamon-menu-editor` installed to use the Menu Editor actions.
- A Linux desktop session running Cinnamon.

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
4. Open **System Settings → Applets**.
5. Find **Classical Menu** and add it to a panel.

The installed applet directory should be:

```text
~/.local/share/cinnamon/applets/classicalMenu@rootloewe/
```

## Configuration

Open the applet’s settings from Cinnamon’s Applets settings or the applet’s context menu. The settings are organized into Appearance, Applications, Favorites, Places, and System pages.

| Setting | Default | Purpose |
| --- | ---: | --- |
| `category-icon-size` | 16 px | Sets the category icon size |
| `application-icon-size` | 24 px | Sets the application icon size |
| `favorites-icon-size` | 16 px | Sets the Favorites icon size |
| `places-icon-size` | 16 px | Sets the Places icon size |
| `system-icon-size` | 16 px | Sets the System icon size |

The Appearance settings let you choose which menu sections are shown. The Places settings let you show or hide individual locations.

## Menu Editor

The Menu Editor can be launched in either of these ways:

- Right-click the applet and choose **Edit menu**.
- Open the applet settings and use the button in the **Menu Editor** section.

Both actions require `cinnamon-menu-editor` to be installed and available in your Cinnamon session.

## Menu layout

The applications menu uses the following layout values:

| Constant | Value |
| --- | ---: |
| `CATEGORY_WIDTH` | 180 px |
| `ROW_HEIGHT` | 28 px |
| `APP_WIDTH` | 280 px |
| `APP_HEIGHT` | 400 px |
| `RECENT_LIMIT` | 20 |

## Development

The applet is written in JavaScript and uses Cinnamon applet interfaces and GJS imports, including:

- `imports.ui.applet`
- `imports.ui.popupMenu`
- `imports.ui.settings`
- `imports.ui.main`
- `imports.misc.util`
- GI modules such as `St`, `Clutter`, `Gio`, `GLib`, `Gtk`, and `CMenu`

Applet settings are defined in `settings-schema.json`. When changing the settings layout, make sure that each page references valid section IDs and that each section references valid setting keys.

The Menu Editor button is a setting key. It should be included in the `menu-editor-section` section, not listed as a section itself.

## Troubleshooting

### The settings window does not open

Check `settings-schema.json` for valid JSON. Also verify that:

- Every section ID listed by a page exists in the layout.
- Every key listed by a section exists in the settings schema.
- The Applications page references `menu-editor-section`, not `menu-editor-button`.

### The Menu Editor does not launch

Check that `cinnamon-menu-editor` is installed and can be launched in your Cinnamon session.

### The applet does not appear

Confirm that the installed directory is named exactly `classicalMenu@rootloewe`. Then restart Cinnamon and check the Cinnamon logs for applet errors.

## License

Add the project’s license here and include the corresponding `LICENSE` file in the repository.

