# Classical Menu

A category-based applications menu applet for the Cinnamon desktop. It replaces the standard applications menu with a menu that groups installed applications by category and provides quick access to Favorites, Places, and System entries like gnome 2.x style.
For the best experience, add the applet to the top panel.

**Applet UUID:** `classicalMenu@rootloewe`

## Features

- Browse installed applications by category.
- Access Favorites, Places, and System entries from the menu.
- Adjust category and application icon sizes in the applet settings.
- Open the Cinnamon Menu Editor from the applet’s right-click context menu or its settings page.
- Customize which menu sections are shown and configure their icon sizes.

## Requirements

- Cinnamon **6.6 
- `cinnamon-menu-editor` installed to use the Menu Editor actions.
- A Linux desktop session running Cinnamon.

The applet uses Cinnamon’s JavaScript applet APIs and GI libraries. Cinnamon applets are written in JavaScript and use Cinnamon-specific interfaces, so this applet is intended for Cinnamon rather than GNOME Shell. <citation src="2,5"></citation>

## Installation

### Install for your user

1. Copy the applet directory into Cinnamon’s local applets folder. The directory name must match the UUID:

   ```bash
   mkdir -p ~/.local/share/cinnamon/applets
   cp -r classicalMenu@rootloewe ~/.local/share/cinnamon/applets/
