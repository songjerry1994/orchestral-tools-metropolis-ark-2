<h1 align="center">Orchestral Tools Metropolis Ark 2 - Cinematic Orchestra Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-44cc11?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><i>Orchestral Tools Metropolis Ark 2 - low strings, brass ensembles, choir samples, dark epic scoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Orchestral Tools Metropolis Ark 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Install Guide</h2>

<p align="center">
  <a href="https://songjerry1994.github.io/orchestral-tools-metropolis-ark-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a low strings articulation browser panel with per-ensemble filtering for basses, celli and contrabass sections.
* Fixed an issue where choir patch round robins reset incorrectly after switching articulations mid-note.
* Improved streaming performance for the brass ensemble patches, reducing disk reads during dense layering.
* Removed the legacy 32-bit VST2 installer target from the Windows package.
* Updated the bundled articulation documentation and keyswitch map to match the current library layout.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2.6.0 | 2026-02-18 | Articulation browser panel, brass streaming fix, legacy installer removed |
| 2.5.2 | 2025-11-04 | Choir round robin fix, keyswitch map refresh, lower RAM footprint |
| 2.5.1 | 2025-08-27 | Windows 11 audio driver compatibility, mic mix preset fixes |
| 2.5.0 | 2025-05-13 | New contrabass sustains, rebalanced low brass patch layers |
| 2.4.3 | 2024-12-09 | Sample path repair tool, installer cleanup, library index rebuild |
​
## Core features

* Low string sections covering basses, celli and contrabass with sustained, spiccato and tremolo articulations.
* Brass ensembles recorded in sections, with dynamic layers mapped to the mod wheel.
* Choir recordings split into men's and women's ensembles with vowel and consonant switches.
* Keyswitch maps for articulation changes without leaving the piano roll.
* Multiple microphone positions with per-position mix controls saved in the patch.
* Library browser with search across articulations, sections and recorded dynamic layers.
* VST3 and standalone Windows builds sharing the same sample content and presets.
* Patch presets stored as files that can be copied between projects and machines.

## Migration from previous versions

Version 2.6 drops the 32-bit VST2 installer target, so hosts that only load 32-bit plugins will no longer see Metropolis Ark 2 after upgrading. Sample content and patch files keep the same format, but the library index is rebuilt on first launch and any custom articulation tags from 2.4 and earlier are not carried over. Mix presets saved with the 2.5 series load as-is.
​
Before upgrading, copy your patch presets folder and any saved mic mix presets to a backup location outside the library directory. Run the 2.6 installer, let it finish the library index rebuild, then import the backed-up presets through the browser's preset import option. Confirm the articulations resolve in each host before removing the backup.

## FAQ

### Do the 2.5 mic mix presets still load in 2.6?

Yes. Mix presets saved in the 2.5 series load without changes, including per-position gain and pan settings. Only articulation tags from 2.4 and earlier need to be recreated.

### Why did the 32-bit plugin disappear after updating?

The 32-bit VST2 target was removed in 2.6. Load the VST3 build in a 64-bit host, or keep a 2.5.x install alongside it if a project depends on the old target.

### Where does the library index rebuild happen?

It runs automatically on the first launch after install and writes to the library folder. The rebuild takes a few minutes depending on drive speed and does not touch patch presets.

### Can I keep 2.5 installed while testing 2.6?

Yes, but install to a separate library folder and point each version at its own location. Sharing one sample directory between versions can trigger a second index rebuild.

## Notes

Metropolis Ark 2 is a sample library from Orchestral Tools. Windows, VST and VST3 are trademarks of their respective owners. Sample content, patch names and library structure belong to Orchestral Tools; this page describes releases and upgrade steps only.

<!-- m:91982f1b2b -->

