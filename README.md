# Worldsmith 1.0.0

An offline worldbuilding and character-reference companion to Wordless.
https://github.com/hackintyre/wordless/tree/main

Offline desktop worldbuilding studio — source and automated Windows build kit.
**This archive does not contain a precompiled EXE.**

## Build and run
1. Extract the ZIP to a NEW local folder on Windows 10/11 x64 (Intel/AMD).
2. Double-click `BUILD_WORLDSMITH_EXE.bat`. Keep internet connected for dependency/build-tool downloads.
3. Wait for SUCCESS. Access the new `dist` folder, then `win-unpacked`.
4. Launch the `Worldsmith.exe` program.
5. Test on copies of documents, then disconnect networking and test again.

## Projects and entries

Use a home tile to open a blank draft. Gray examples are hints only. Name the entry and click Save to add it to the library. The first save lets you choose one `.smithy` project file. Subsequent saves update that file and keep the preceding save in `.smithy.bak` beside it. The toolbar shows the folder and filename; hover for the full path. Use **Open .smithy** inside the portable app (Windows file associations are not installed).

Separate libraries cover World, Characters, Notes, Items, and Maps. Use the New menu for countries, cities, governments, factions, cultures, religions, systems, and events. Custom dropdown choices become available to future entries of the same type after you save. Pin saved entries to view them in the Reference pane. An Empty document is a freeform reference note, not a rich-text editor.

Use **Import 0.1 folder** to migrate a folder containing `worldsmith.json`. Save the imported project as a `.smithy` file. Your original folder is not modified.

## Maps and appearance

Use **Map maker** for a seeded region or whole-planet map. Adjust the landform, scale and climate, sculpt terrain, and add place names and realm capitals. Toggle layers for rivers, biomes, relief and borders; export the visible map as PNG. Maps simulate plausible fictional terrain, not survey-grade geography or a physical climate model. Map settings and edits are saved in the project file.

Pick one of the Wordless palettes (Autumn, Retro, Snow, Stars, Fireflies) or Midnight for dark mode. Map sliders and checkboxes follow the selected theme. Turn the ambient scene off without changing the palette. Everything runs locally after the build.
