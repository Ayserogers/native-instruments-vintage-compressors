<h1 align="center">Native Instruments Vintage Compressors - Classic Compressor Emulation Plugins for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat" alt="Version 2026"></p>

<p align="center"><i>Native Instruments Vintage Compressors - vintage compressor plugins, sidechain filtering, parallel mix control, Windows VST</i></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Vintage Compressors on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🖱️ Download Button</h2>

<p align="center">
  <a href="https://ayserogers.github.io/native-instruments-vintage-compressors/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a sidechain high-pass filter with a 20 Hz to 2 kHz sweep range on all three compressor models, adjustable from the new SC Filter panel.
* Fixed an issue where the parallel mix knob reset to 100 percent wet after reopening a project saved in a previous version.
* Improved CPU efficiency on multi-instance sessions, reducing per-plugin load by roughly 18 percent at 96 kHz buffer sizes.
* Removed the legacy 32-bit VST2 build from the installer package; only 64-bit VST3 and AAX formats are installed now.
* Updated the bundled preset library to 214 presets and added folder grouping for drum bus, vocal, and mix bus chains.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 1.4.2 | 2026-02-11 | Sidechain filter sweep, parallel mix fix, lower CPU load |
| 1.4.1 | 2025-11-27 | Preset browser folder grouping, AAX crash fix |
| 1.4.0 | 2025-09-16 | Reworked gain reduction meters, new saturation stage |
| 1.3.6 | 2025-06-04 | VST3 project restore fix, installer cleanup |
| 1.3.5 | 2025-03-19 | Attack and release curve smoothing, mouse drag precision |

## Core features

* Emulates three classic studio compressor circuits, each with its own fixed ratio character and knee behavior.
* Provides adjustable attack, release, threshold, and makeup gain per model.
* Offers sidechain filtering with low-pass and high-pass stages to control what triggers gain reduction.
* Includes a parallel mix control for blending compressed and dry signal within the plugin.
* Ships a preset library organized by source type, with user preset save and recall.
* Supports 64-bit VST3 and AAX formats in host applications such as Cubase, Ableton Live, and Pro Tools.
* Displays continuous gain reduction metering alongside input and output level readouts.

## Migration from previous versions

Version 1.4 changes where user presets are stored. Presets saved under the previous major version now live in a versioned user folder, and projects created before 1.4 will load with the sidechain filter bypassed until you re-enable it manually. The 32-bit VST2 target is gone, so any project referencing that plugin format will need the 64-bit VST3 instance swapped in.

Before upgrading, open your DAW and export any custom presets you want to keep, or copy the contents of your old preset folder to a backup location. After running the 1.4.2 installer on Windows, launch any host and use the preset browser's Import function to bring the backed-up files into the new folder. Then reopen older projects and confirm that the parallel mix value and sidechain filter state match what you expect.

## FAQ

### Why does my old project show the sidechain filter as off after updating?

Settings saved before version 1.4 did not store a sidechain filter state, so the plugin defaults to bypassed. Open the SC Filter panel and set your preferred cutoff, then resave the project.
​
### Can I run the VST3 and AAX versions in the same session?

Yes. Both formats install side by side and share the same preset library. Only one instance per track is needed, and gain reduction metering stays independent per instance.

### What happened to the 32-bit VST2 plugin?

It was removed in version 1.4.0. Hosts that only load 32-bit plugins cannot use the current release, so switch those tracks to a 64-bit host or use a bit bridge.

### Where are my user presets stored on Windows?

Under your Documents folder in the Native Instruments Vintage Compressors subfolder, inside the version-numbered user preset directory. The preset browser's Import and Export buttons read and write to that location.

## Notes

Vintage Compressors is a Native Instruments product. Native Instruments, the Native Instruments logo, and the compressor model names are trademarks of their respective owners. Plugin format names VST3 and AAX belong to their respective developers.

<!-- m:833406b110 -->

