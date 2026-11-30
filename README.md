# Zarth Black

A falling-notes Black MIDI player written in **C#** using **Avalonia 11**. Built to handle huge, dense MIDI files, with OmniMIDI output, SoundFont playback, and a 3D renderer.

<!-- Add screenshots or badges here once their URLs are available.
![Classic renderer](path/to/classic.png)
![MIDITrail+ renderer](path/to/miditrail-plus.png)

this is for Axo1679
-->

## Features

- **Classic renderer** — falling notes with shading, hit glow, a glossy lit keyboard, and a statistics overlay showing notes played, NPS, keys down, and FPS.
- **MIDITrail+ renderer** — perspective 3D notes flowing toward a 3D keyboard, with camera presets and full camera controls.
- **Playback controls** — play/pause, stop, playback speed, and a seek bar.
- **Compressed MIDI support** — load `.gz` and `.zip` files.
- **Audio output** — OmniMIDI (KDMAPI), the Windows MIDI mapper, or a built-in SoundFont synthesizer.
- **Custom note colors** — Rainbow, Neon, Fire, Ice, Pastel, Synthesia, and White presets, or a custom hex color per MIDI channel.
- **Drag and drop** — drag a `.mid` file onto the executable to open it.

## Getting Started

### Requirements

- .NET 10 SDK (for building and running from source). <!-- if Axo1679 does put the source -->
- Windows for audio playback. Visuals also work on macOS and Linux.

### Run from Source

Run the following commands from the project directory:

```powershell
# Run the player
dotnet run -c Release

# Open a MIDI file directly
dotnet run -c Release -- "C:\path\song.mid"
```

### Build a Windows Executable

Build a self-contained, single-file Windows x64 executable:

```powershell
dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true
```

> [!IMPORTANT]
> Always use the **Release** configuration for performance testing and normal playback. Debug builds are several times slower.

## Controls

| Input | Action |
| :--- | :--- |
| `Space` | Play / pause |
| `←` / `→` | Seek backward / forward by 5 seconds |
| `F11` | Toggle fullscreen |
| `H` | Hide the UI |
| `☰` | Open the settings drawer |

Fall time, 88-key mode, overlay and glow toggles, note colors, and audio settings are available in the settings drawer.

## Audio

### Supported Audio Outputs

| Audio output | Availability | Notes |
| :--- | :--- | :--- |
| OmniMIDI (KDMAPI) | Windows | Recommended for dense Black MIDIs; requires OmniMIDI to be installed. |
| Windows MIDI mapper | Windows | Fallback output, typically Microsoft GS Wavetable Synth. |
| Built-in SoundFont synth | Windows | Software synthesis using MeltySynth and NAudio. |

On macOS and Linux, the visuals work, but audio playback is currently unavailable.

### SoundFonts

Click **Load SF2…** to load a SoundFont using the built-in synthesizer. Click **Use OmniMIDI / system** to switch back to the default MIDI output.

> [!NOTE]
> The built-in synth is software-rendered and limited to 256 voices. Very dense Black MIDIs may sound thinner than they do with OmniMIDI. For these files, loading the SoundFont directly into OmniMIDI is recommended.

## MIDITrail+ Renderer

To enable MIDITrail+, open **Settings (☰) → RENDERER → MIDITrail+**. The default renderer is **Classic**.

MIDITrail+ is a CPU-based recreation of the visual style of Zenith's `MIDITrail++` render plugin.

### Camera and Rendering Settings

- **Camera presets:** Far, Medium, Close, Top, Perspective, and Very Close.
- **Camera controls:** FOV, tilt, turn, spin, X/Y/Z offsets, forward/backward render distance, and vertical notes.
- **3D keyboard:** key tilt and press effects, first/last key, same-width or piano-layout notes, and adjustable note width ratio.
- **Note effects:** keyboard clipping, tint and size changes on hit, and additive note aura using a ring image or soft glow.
- **Fall time:** the setting in the **DISPLAY** section determines how many seconds fit into 14 world units. Increasing the render distance makes more playback time visible.

Renderer settings are saved to `miditrail_plus.json` alongside the executable.

### Features Not Yet Ported

- 3D box notes
- Strength from velocity
- Per-track left/right color gradients
- Custom aura images
- Named profiles

## Project Structure

```text
ZarthBlack/
├── Midi/
│   ├── MidiLoader.cs          # SMF parser, tempo map, SMPTE, .gz/.zip
│   └── MidiSong.cs
├── Audio/
│   ├── Player.cs              # Transport clock and feeder thread
│   ├── MidiOut.cs             # KDMAPI / winmm output
│   └── SfOut.cs               # SoundFont synthesizer
├── Rendering/
│   ├── NoteView.cs            # CPU rasteriser
│   ├── TrailRenderer.cs
│   ├── TrailSettings.cs
│   └── Palettes.cs
├── Assets/                    # Piano, background, note and aura textures
├── MainWindow.axaml            # Main UI
├── MainWindow.axaml.cs
├── TrailPanel.cs
├── ColorsWindow.cs
└── ZarthBlack.csproj
```

## Limitations

- Note colors are assigned per MIDI channel rather than per track.
- Overlapping notes on the same key are clipped visually. Audio playback is unaffected.
- Memory usage while loading is roughly 16–20 bytes per note event, excluding any additional application overhead. Extremely large MIDI files may require substantial RAM.
- `.xz`, `.7z`, and `.rar` compression formats are not supported.
- Density graphs, full bloom effects, and video rendering are not currently implemented.

## License

Zarth Black is released under the [MIT License](LICENSE).

### Third-Party Libraries and Credits

Zarth Black uses the following MIT-licensed libraries:

- [Avalonia](https://github.com/AvaloniaUI/Avalonia)
- [MeltySynth](https://github.com/sinshu/meltysynth)
- [NAudio](https://github.com/naudio/NAudio)

The MIDITrail+ renderer recreates the visual style of Zenith's `MIDITrail++` render plugin. Refer to the original project for its own licensing terms.
