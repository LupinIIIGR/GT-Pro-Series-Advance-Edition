# GT Pro Series: Advance Edition v1.0.0

**An unofficial, free, non-commercial fan modification for GT Pro Series on Wii.**

Developed by **LupinIIIGR**. Advance Edition expands controller support, local multiplayer, accessibility and presentation while preserving the original game's identity, cars and tracks. It is a patch package, not a standalone game.

<p align="center">
  <img src="assets/title_screens_regions.gif" alt="GT Pro Series: Advance Edition title screens" width="560"><br>
  <em>PAL (<code>RGTP41</code>) · NTSC (<code>RGTE41</code>) · NTSC-J (<code>RGTJBL</code>)</em>
</p>

## Supported editions

The package supports the original disc 0, revision 0 releases below. Use the manifest that matches your own game; do not combine regional patches.

| Region | Disc ID | Default language* | Default speed unit | Riivolution manifest |
| --- | --- | --- | --- | --- |
| PAL | `RGTP41` | English | km/h | `riivolution/gtpro_pal_RGTP41.xml` |
| NTSC | `RGTE41` | English | MPH | `riivolution/gtpro_ntsc_RGTE41.xml` |
| NTSC-J | `RGTJBL` | 日本語 | km/h | `riivolution/gtpro_ntsc_j_RGTJBL.xml` |

\* When no saved language preference exists. Language and speed units can be selected independently.

## Features

### Controllers and local multiplayer

- Local multiplayer for up to four human players, with mixed Wii Remote, GameCube Controller, Classic Controller and Classic Controller Pro support.
- Native GameCube controller ports on compatible Wii hardware, plus support for the Wii U GameCube Controller Adapter (WUP-028) through the included USB controller implementation on supported setups.
- Individual controller registration in confirmation order, independent physical controller routing, automatic slot compaction in the VS lobby and controller-specific icons. Disconnecting or cancelling registration releases the relevant slot; the lobby requires at least two players before P1 confirms the race.
- Individual disconnection warnings in English and Japanese, with reconnection confirmation; HOME handling on physical Wii Remotes and continuous GameCube port polling.
- Five driving presets (Type A–E) and a CUSTOM editor for GameCube, Classic and Classic Pro, with animated tabs, scrolling previews, controller-specific diagrams and button icons.
- Classic / Classic Pro steering using the left stick or D-pad, and pause with **+**. GameCube pause uses **START**. Wii Remote retains the original control schemes and tilt steering; the tilt warning is aligned within each split-screen viewport.
- Per-player GameCube and Classic-family profiles, saved mappings and supported rumble settings. Classic and Classic Pro share a profile per player.
- Wii Remote and GameCube rumble controls, individual routing, timed previews, bounded Wii Remote race pulses and USB adapter rumble-stop handling. Classic and Classic Pro deliberately save with rumble OFF.
- Controller menu improvements, compact player selection, optimized texture atlases and language-specific caching/preloading to reduce loading overhead. Short transitions may still cause stutter on hardware.
- USB adapter input handling and anti-dimming support; results may depend on the console and adapter configuration.

<p align="center">
  <img src="assets/controls_classic_custom.gif" alt="Classic Controller CUSTOM button configuration" width="360">
  <img src="assets/controls_gamecube_presets.gif" alt="GameCube Controller driving presets" width="360">
</p>

### Language, display and visual presentation

- English and Japanese (日本語) menus across all three regions, including Mode Select, Garage, car and course selection, licenses, cups, VS, save screens, ghost menus, controller configuration and results.
- Switch the menu language under **Options → Screen → Language** (言語). The saved language is restored when restarting the game. The flashing Start prompt and subsequent notices follow the selected language; the original first Wii Remote strap notice retains its native behavior.
- Independent **Normal / Wide** display and **MPH / km/h** speed-unit options under **Options → Screen**; speedometer units update after confirmation. A language-save failure keeps the active language and displays an error.
- Original car names and model designations with the regional presentation appropriate to the selected language, including the kana line where applicable in Japanese.
- Refreshed title-screen artwork featuring the Nissan Skyline GT-R R34, the original-style blue logo and gold Advance Edition subtitle, with region-appropriate copyright notices.
- Advance Edition branding on the left menu sidebar, bilingual fan-made disclaimer and LupinIIIGR signature with the public version and regional designation in menu / Information, Retry and Loading screens. The signature is hidden while cars are on track, including Demo Run, Replay and Ghost Time.
- Refined VS and Options scrolling labels, cleaner menu panels, controller graphics and split-screen indicators.

<p align="center">
  <img src="assets/options_screen.gif" alt="Screen options for language, display and speed units" width="460">
</p>

### Racing, VS and replay

- Expanded VS course selection, derived from Quick Race, with Normal / Reverse track direction and CPU Opponents and Handicap options.
- Up to six cars in VS with CPU Opponents enabled: 2 humans + 4 CPU, 3 + 3 or 4 + 2. With CPU Opponents disabled, only human participants race.
- Six-position VS results, human-only individual finish indicators and turn guidance, and distance-dependent CPU engine volume in VS.
- Improved VS quick-race handling and replay behavior. In VS replay with CPU opponents, player cameras are used rather than the automatic CPU-targeting view.
- A dynamic spectator camera occupies the fourth viewport in three-human VS races, using the original automatic replay camera logic and targeting eligible human racers. It preserves the countdown opening and freezes camera switching during Pause / HOME.
- Drift Combo Mode Demo Run from the Garage with recorded steering and pedal input; corrected Japanese demo startup and countdown behavior. Controller-appropriate steering-wheel graphics are used for P1.
- KIDS driving assistance and shared-pedal support from the NTSC-J release are available in PAL and NTSC in the supported modes, with the original-style KIDS Garage indicator.

<p align="center">
  <img src="assets/quick_race_kids.gif" alt="KIDS driving assistance in Quick Race" width="460">
</p>

<p align="center">
  <img src="assets/vs_lobby.gif" alt="VS lobby and player registration" width="360">
  <img src="assets/vs_car_select.gif" alt="VS car selection" width="360">
</p>

<p align="center">
  <img src="assets/vs_course_cpu.gif" alt="VS course selection and CPU opponents" width="360">
  <img src="assets/vs_race_3p_6cars.gif" alt="Three-player VS race with six cars and a spectator camera" width="360">
</p>

## Classic Controller / Classic Controller Pro presets

Open **Controls → Button Configuration**, select the player, and choose a preset with Left / Right. Confirm with **A**. All five presets steer with the left stick or D-pad and pause with **+**.

| Type | Accelerate / Brake | Gear up / down | Handbrake | Horn | View | Rear view |
| --- | --- | --- | --- | --- | --- | --- |
| A | A / B | R / L | Y | ZR | X | ZL |
| B | ZR / ZL | A / B | Y | R | X | L |
| C | ZR / ZL | R / L | A | Y | X | B |
| D | A / B | Right stick ↑ / ↓ | R | ZR | X | ZL |
| E | ZR / B | X / Y | ZL | R | L | A |

### CUSTOM controls

1. Select **CUSTOM** and press **A**. Move Up / Down to select an action.
2. Press **A**, release the controls, then press the desired button or move the stick in the desired direction. A and B can also be assigned. If the input is already assigned, the two actions swap inputs.
3. Press **+** (Classic / Classic Pro) or **START** (GameCube) during capture to cancel the assignment.
4. Press **X (Restore)** to reset the draft to Type A. Select **Save & Apply** to save. Classic / Classic Pro save directly with rumble OFF; GameCube opens the rumble prompt (A confirms; B returns to the editor without losing the draft).
5. Press **B** from the editor to discard the draft and return to the preset selector.

For Wii Remote and GameCube presets, the Rumble ON/OFF prompt remains available. Select with Left / Right, confirm with A or return with B.

## Installation — Riivolution

Not sure which regional edition you own? Download the Universal package (GTPro_Series_Advance_Edition_v1.0.0_Universal.zip), which includes all three editions (PAL, NTSC, and NTSC-J).

### Wii / Wii U (vWii)

1. Obtain Riivolution for your compatible homebrew setup and use your own original GT Pro Series disc.
2. Download the release ZIP and extract it to a new folder. Do not mix it with an older patch installation.
3. Copy the `riivolution/` folder and the matching `gtpro_pal_RGTP41/`, `gtpro_ntsc_RGTE41/` or `gtpro_ntsc_j_RGTJBL/` folder to the root of your SD card. Keep their names and layout unchanged. All three regional folders may coexist.
4. Launch Riivolution with the original disc inserted. Enable **GT Pro Series: Advance Edition v1.0.0** and disable conflicting patches for the same game.
5. Launch the game normally.

Example SD layout for PAL:

```text
SD:/
├── gtpro_pal_RGTP41/
│   └── (runtime patch files)
└── riivolution/
    └── gtpro_pal_RGTP41.xml
```

On vWii, use only a homebrew environment and disc access method compatible with your Wii U configuration. This package does not install or modify system software.

### Dolphin

1. Extract the entire ZIP into one new folder.
2. In Dolphin, right-click your own clean GT Pro Series game image and choose **Start with Riivolution Patches…** (in a version that supports this feature).
3. Select the matching XML from `riivolution/`, enable **GT Pro Series: Advance Edition v1.0.0**, and launch from a cold start.
4. Configure the emulated or connected controllers in Dolphin as appropriate. Do not resume a save state made with another executable or patch version.

### Wii U Wii Virtual Console (WiiVC)

The release's runtime base has been reported working on WiiVC by the project maintainer. A WiiVC installation requires a separately prepared game image and an appropriate injection setup using your own original game backup. The public ZIP is a Riivolution package, not a ready-made WiiVC title, ISO/WBFS builder or injector. Do not apply these patches on top of a previously modified image.

The Wii U GamePad may be detected as a horizontal Wii Remote rather than a Classic Controller, even with the relevant injector option enabled. Full GamePad-as-Classic support is not guaranteed. Use a supported alternative controller where necessary.

## Compatibility

| Platform / device | Status / notes |
| --- | --- |
| Nintendo Wii | Working on the release runtime base, as reported by the project maintainer; Riivolution is the intended public installation path. |
| Wii U vWii | Intended for compatible vWii homebrew setups; not separately certified here for every configuration. |
| Wii U WiiVC | Working on the release runtime base, as reported by the maintainer; external image preparation required. GamePad limitation applies. |
| Dolphin | Working on the release runtime base, as reported by the maintainer; use a Riivolution-capable version. |
| Wii Remote | Supported, including native tilt controls and rumble. |
| GameCube Controller (SI) | Supported on consoles with native GameCube controller ports or appropriately configured emulation. |
| GameCube Controller (USB) | WUP-028 support is included; adapter, platform and rumble behavior can vary. |
| Classic Controller / Classic Controller Pro | Supported via Wii Remote extension or compatible emulation. Rumble is OFF by design. |
| Wii U GamePad | Limited; correct recognition as a Classic Controller is not guaranteed. |

Platform-level confirmation does not imply exhaustive testing of every region, controller, multiplayer combination or injector configuration.

## Saved data

Back up your original save data before installing or updating the patch. Controller profiles, presets and language preferences are stored through the game's save mechanism. Existing supported mod profiles are restored when available; the appropriate regional defaults are used in the absence of a language preference. To return to the unmodified game, launch the clean original without the Riivolution patch. Restore your backed-up save if necessary. Do not use save states as a substitute for a save backup, and do not assume that saves can be moved between regions.

## Japanese localization

The Japanese interface is based on the original NTSC-J release, with additional localized labels for Advance Edition features. English and Japanese are available in every supported region. Original car names, manufacturer designations and region-specific presentation are intentionally retained. Translation, typography and text-fit issues may remain, especially in newly introduced controller and multiplayer screens. Native Japanese speakers are welcome to suggest corrections with context and natural wording.

## Bug reports and translation feedback

Use the repository's Issues section (if enabled). Please include:

- Public version (v1.0.0), region/disc ID and game revision.
- Platform (Wii, vWii, WiiVC or Dolphin), relevant system/emulator version, installation method and connected controller models; for WiiVC, specify the injector settings if relevant.
- Language, game mode, screen, player slot, controller preset and CPU Opponents setting, as applicable.
- Steps to reproduce, expected and actual behavior, frequency, and whether the same behavior occurs with an unmodified game.
- A screenshot, short video or relevant log when possible. For translations, quote the current text, proposed correction and context.

Please do not attach game images, copyrighted game dumps, keys or other unauthorized material. Search existing reports before opening duplicates.

## Roadmap

The priority after v1.0.0 is stability, compatibility and feedback on the existing features. Potential maintenance updates may address reproducible bugs, Japanese/English localization refinements, controller behavior (including WiiVC GamePad detection) and performance where feasible. Improvements to engine audio may be explored separately if technically viable and appropriate permissions are available. There is no committed schedule.

## Credits and legal disclaimer

Advance Edition is developed by **LupinIIIGR** as an independent fan project. GT Pro Series was developed by MTO Inc.; the original releases and associated rights belong to their respective owners, including the relevant publishers and platform holders. Thanks to the original developers and the community providing testing and translation feedback.

<img src="assets/fan_disclaimer.gif" alt="Unofficial Fan-Made Modification — LupinIIIGR" width="520">

**UNOFFICIAL FAN-MADE MODIFICATION**

This is a free, non-commercial fan project. Not affiliated with or endorsed by MTO Inc., Ubisoft, or Nintendo. All original trademarks and assets belong to their respective owners.

This distribution requires a lawfully obtained original game. It does not contain a full game image, the original game executable, or the optional disc-channel banner/audio or development tools. Modified texture assets may incorporate original copyrighted artwork; this disclaimer does not grant permission to redistribute that artwork. Publication and redistribution remain subject to the applicable rights and permissions. Do not sell the modification or bundle it with unauthorized copies of the game. No ownership of original third-party assets is claimed. No warranty is offered.
