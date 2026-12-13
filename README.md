<h1 align="center">Goodhertz Canopener Studio - Headphone Crossfeed Mixing Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a65c2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Goodhertz Canopener Studio - crossfeed plugin, headphone mixing, speaker simulation, ear fatigue reduction</i></p>

<p align="center"><img src="./assets/cover.png" alt="Goodhertz Canopener Studio on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Start the Installer</h2>

<p align="center">
  <a href="https://fengdias2003.github.io/goodhertz-canopener-studio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Goodhertz Canopener Studio

Goodhertz Canopener Studio is a crossfeed audio plugin from Goodhertz that simulates speaker listening on headphones. It blends left and right channels to reduce ear fatigue during long mixing and mastering sessions.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU or network | No GPU required; internet for license activation | Internet for updates and license management |
| Storage | 200 MB free | 500 MB free |
| Plugin format | VST3 or AAX host | VST3 in a 64-bit DAW |

## Recipes

### Recipe 1: Insert Canopener Studio on your master bus

Apply crossfeed across the full mix to judge stereo balance on headphones.

1. Open your DAW and load a mix session.
2. Add Goodhertz Canopener Studio to the master output insert slot.
3. Confirm the plugin appears in the VST3 list under Goodhertz.
4. Set the crossfeed amount to a low starting value before playback.

**Gotcha:** Placing the plugin before a limiter changes its output level, so insert it after gain-staging plugins.

### Recipe 2: Tune crossfeed amount for a reference track

Dial in the crossfeed level that matches how a familiar commercial track translates.

1. Load a reference track on a separate audio channel.
2. Route it through the master bus so Canopener Studio processes it.
3. Sweep the crossfeed control while A/B switching against your mix.
4. Note the value that sounds closest to your speaker setup.

**Gotcha:** Very high crossfeed settings can collapse width, so verify on speakers before committing.

### Recipe 3: Save a preset for a headphone model

Store settings that suit a specific pair of headphones for repeat use.

1. Adjust crossfeed and output gain to taste on the master bus.
2. Click the preset menu in the plugin header.
3. Choose Save Preset and name it after your headphone model.
4. Recall the preset on future sessions from the same menu.

**Gotcha:** Presets store gain values, so recheck levels if you switch interfaces or headphones.

### Recipe 4: Automate crossfeed bypass for quick comparisons

Toggle the plugin on and off across a section to compare headphone and speaker-style listening.

1. Enable the host's parameter automation for Canopener Studio.
2. Arm bypass or mix amount as an automation lane.
3. Draw on and off points at section boundaries.
4. Play back and confirm the transitions are click-free.
​
**Gotcha:** Automating bypass can cause level jumps if output gain differs from unity.
​
### Recipe 5: Reduce ear fatigue during a long session

Lower crossfeed intensity settings tuned for extended listening.

1. Start with a moderate crossfeed amount rather than an extreme value.
2. Take a short break, then re-evaluate the mix balance.
3. Trim output gain so loudness stays consistent.
4. Save the adjusted settings as a session preset.

**Gotcha:** Lowering crossfeed too far removes the speaker illusion and defeats the purpose.

### Recipe 6: Export a mix with crossfeed engaged

Render a final file that reflects the processed headphone monitoring.

1. Confirm Canopener Studio is active on the master bus.
2. Check output gain against your target loudness.
3. Set the export range and format in the DAW render dialog.
4. Render the file and audition it on headphones and speakers.

**Gotcha:** Some hosts render offline faster than real time, so verify the plugin initializes before export.

## FAQ

### Does Canopener Studio work in any VST3 host?
​
It loads as a VST3 or AAX plugin, so any 64-bit DAW that supports those formats can host it.
​
### Can I use Canopener Studio on individual tracks instead of the master?

Yes, but crossfeed is designed for full-mix monitoring, so track-level use changes stereo behavior differently.

### Does Canopener Studio require an internet connection?

License activation needs a connection initially, after which offline use is possible.

### Can I compare settings between two headphone pairs?

Save separate presets per model and switch between them from the preset menu.

## Notes

Goodhertz Canopener Studio is a product of Goodhertz, Inc. All trademarks belong to their respective owners. Feature availability and system behavior may change between releases, so check the vendor documentation for the current version.

<!-- m:6022899253 -->

