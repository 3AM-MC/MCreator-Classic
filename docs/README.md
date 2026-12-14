# MCreator Classic

MCreator Classic brings the visual style of MCreator 1.8.1 to modern MCreator.
It combines a dark gray workspace, classic toolbars, lime green accents, classic
icons, twelve classic workspace backgrounds, the old dark code editor palette,
and classic Blockly colors.

## Supported versions

- MCreator 2026.1, 2026.2, and 2026.3
- Java 25 for building from source

## Build

From the project root, run one of the following commands:

```bash
./gradlew clean build
```

```powershell
.\gradlew.bat clean build
```

The plugin archive is written to `build/libs/mcreator_classic-2026.zip`.

## Install

1. Open MCreator and install the generated ZIP through its plugin manager, or
   place the ZIP in the MCreator `plugins` directory.
2. Restart MCreator if requested.
3. Open Preferences, go to Themes, and select **MCreator Classic**.

The theme has no configurable options. It makes no network requests at runtime.
The Gradle wrapper downloads the Gradle distribution from the official public
URL when a local distribution is not already cached.

## Backgrounds

The theme includes twelve background images from MCreator 1.8.1, tuned to keep
their contrast and color after MCreator's automatic background overlay. MCreator
picks one of the theme backgrounds at startup when Preferences > Background >
Background source is set to `All` (the default) or `Current theme`.

## Translucent Procedure canvas

The Procedure editor only lets the UI background show through when MCreator's
built-in preference is enabled. Open Preferences > Blockly and enable
**Enable translucent background**, then reopen the Procedure editor. Keep the
background source set to `All` or `Current theme` so a background image is
active. This preference is off by default in MCreator and is not a theme option.

## Credits and license

Created by LitQA and LinLing. Visual styling is based on the classic MCreator
1.8.1 interface.

Licensed under the Creative Commons Attribution-NonCommercial 4.0 International
License. See the `LICENSE` file in the plugin archive for the license notice.

Source: https://github.com/litQA/MCreator-Classic
