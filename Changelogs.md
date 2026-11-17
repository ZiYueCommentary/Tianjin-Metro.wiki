## 1.1.3.261117

* Optimized ID generation of dynamic textures.
* Optimized animation logic of PSD and APG Doors.

## 1.1.3

* Fixed "Duplicate Sidings" feature may cause train configs to be emptied.
* Added "Outbound Transfer" feature.
* Added "Ticket Barrier (Outbound transfer)" and its Tianjin variant.
* Added "Railway Sign (Single)".
* General translation updates.

## 1.1.2

* Fixed the wrong rendering when Metal Pole placed below a full cube.
* Fixed Railway Sign crashes the game when interacted with up or down direction.
* Fixed Tianjin Railway Sign can't use Wrench to interact.

## 1.1.1

* Now Railway Sign Walls can be placed on the ground.
* Now you can use Wrench to toggle font of Railway Sign Walls.
* Fixed PIDS Tianjin Single breaks the wrong block when broken.
* Added link support for PIDS Tianjin, can be opened with a right click.
* Added "Duplicate" to the route edit screen.
* Added "Automatic Platform Gates (Single)" and "Platform Screen Doors (Single)".
* Added "Disable filters" config.
* Various optimizations.

## 1.1.0

* **Now Tianjin Metro requires Java 17 to run.**
* Fixed Route Map Plate's fixed text size affected by texture resolution.
* Added "Duplicate settings to other sidings" in the siding config screen.
* Added "playerDetectRange" gamerule for "Player Detector".
* Added "Smoke Alarm" block and "smokeAlarmRange" gamerule.
* Added custom color mosaic tile block, slab, and stairs.
* Added "PIDS Tianjin Single".

## 1.0.2

* Fixed dynamic texture causing index-out-of-bounds exception.
* Added dynamic texture max size config option.

## 1.0.1

* Fixed the wrong route color on Station Name (Tianjin) and Route Map (Line 9).
* Fixed PIDS (Tianjin) crashes when the advertisement categories are invalid.
* Fixed config screen cannot be open in Forge.
* Fixed PIDS (Tianjin) stop rendering when two categories render at the same time.
* Fixed interchanges render may causing index-out-of-bounds exception on Route Map (Line 9), PSD (Line 9), and APG (Line 1).
* Fixed Route Map (Line 9) causing index-out-of-bounds exception when the interchange list is too long.
* Optimized station name rendering of PSD (Line 9).

## 1.0.0

* Fixed broken languages.
* Added "Station Sign" and "Station Sign (Line 9)".
* Added "Trash Can".
* Added "Route Map (Line 9)".
* Added "Station Name Sign (Tianjin)".
* Added "Passenger Information Display System (Tianjin)".
* Added advertisement system.

## 1.0.0-prerelease-1

* Changed model of APG Glass End (Tianjin, Line 1).
* Now interchanges on route maps of APG (Tianjin, Line 1) render their own colors.
* Now Ceiling (No light) won't light.
* Now PSDs and APGs of the mod have independent models and textures.
* Added Central Config system.
* Added more footers for the config screen.
* Added "Platform Slabs" variants for all Tianjin platform blocks.
* Added "Ticket Barrier (Tianjin)".
* Added "Automatic Platform Gates (Tianjin, Jinjing Line)".

## 1.0.0-beta-5

* Added compatibility with MTR 4.0.0-prerelease.2.
* Now Tianjin Metro requires Cloth Config API to open its config screen.
* Now hidden-routes will not be displayed on Tianjin route maps.
* Now Station Name Entrance Tianjin use nearby style when placing.
* Now Station Name Projector supports rendering with custom color.
* Fixed crashing when exiting the config screen which opened from the game main menu.
* Fixed Station Navigator route config screen cannot be open in Forge.
* Added "Disable dynamic textures" config.
* Added "Disable train rendering" config.
* Added "Time Display (Even)".
* Added "Automatic Platform Gates (Tianjin, Line 1)".
* Added "No Entering Sign".
* Added "Ceiling (Tianjin)" and its variants.
* Various optimizations.

## 1.0.0-beta-4

* Added compatibility with MTR 4.0.0-beta-16.
* Added config for rotating the station names on the route maps.
* Added "Station Navigator".
* Added "Station Name Projector (Line 1)".
* Added Platform Screen Doors (Tianjin, Jinjing Line).

## 1.0.0-beta-3-hotfix-1

* Added compatibility with MTR 4.0.0-beta-14.
* Fixed missing texture on Platform (Tianjin, Line 11).
* Fixed Railway Sign (Wall, Double) cannot save some signs properly.

## 1.0.0-beta-3

* Added many signs.
* Added Station Name (Entrance, Tianjin, Jinjing Line) and Station Name (Entrance, Tianjin, Jinjing Line, Pinyin).
* Added Platform (Tianjin, Line 11).
* Added "Security Check" Sign.
* Rotated the station names on the route maps of Platform Doors (Tianjin).
* Fixed Station Name Plate cannot display properly after rejoining the save.
* Fixed some railway signs cannot be saved properly.
* Various optimization.

## 1.0.0-beta-2-hotfix-3

* Added compatibility with MTR 4.0.0-beta-13.
* Fixed unrunnable Forge server-side mod.
* Removed translations for MTR mod.

## 1.0.0-beta-2-hotfix-2

* Added compatibility with MTR 4.0.0-beta-11.

## 1.0.0-beta-2-hotfix-1

* Added compatibility with MTR 4.0.0-beta-10.
* Fixed the rendering issue of the Tianjin Exit Letter sign.

## 1.0.0-beta-2

* Added compatibility with MTR 4.0.0-beta-9.
* Added translations for MTR mod until they are embedded in MTR mod.
* Added "[Prevent Block Falling](Prevent-block-falling)" gamerule.
* Added Automatic Platform Gates (Tianjin).
* Added Automatic Platform Gates (Tianjin, Line 9).
* Added Platform Screen Doors (Tianjin, Line 9).
* Added Metal Pole (Line 9).
* Added High Speed Repeater.
* Added Metal Detection Door.
* Fixed the incorrect time on Time Display.
* Fixed Railway Sign (Wall), Railway Sign (Wall, Double), and Railway Sign (Wall, Big) are break automatically when blocks near the end are updated.
* Fixed bugs related to sitting down on [Bench](Bench).
* Fixed the "Bound For" sign out-of-width bug.
* Changed icons of Station Name Plate, Station Name (Entrance, Tianjin, Pinyin) and Station Name (Entrance, Tianjin, Line 9, Pinyin).
* Now PSD (Tianjin), APG (Tianjin), and APG (Tianjin, Line 9) will display route maps at the terminal station.