Zarth Black

A falling-notes black MIDI player written in C# with Avalonia 11. Built to handle huge, dense MIDI files, with OmniMIDI output, SoundFont playback and a 3D renderer.

Show Image Show Image

Features
Falling-notes view with shaded notes, hit glow, glossy lit keyboard and a stats overlay (notes played, NPS, keys down, FPS)
MIDITrail+ renderer: perspective 3D notes flowing toward a 3D keyboard, with camera presets and full camera controls
Playback controls: play/pause, stop, speed, seek bar
Compressed MIDI loading (.gz, .zip)
Audio through OmniMIDI (KDMAPI), the Windows MIDI mapper, or a built-in SoundFont synth
Note color presets (Rainbow, Neon, Fire, Ice, Pastel, Synthesia, White) or a custom hex color per MIDI channel
Drag a .mid onto the .exe to open it
Getting started

Requires the .NET 8 SDK.

bash
# run
dotnet run -c Release
dotnet run -c Release -- "C:\path\song.mid"

# build a single-file Windows executable
dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true

Use Release. Debug builds are several times slower.

Controls
Input	Action
Space	Play / pause
← / →	Seek −5 s / +5 s
F11	Fullscreen
H	Hide UI
☰	Open the settings drawer

Fall time, 88-key mode, overlay and glow toggles, colors and audio are all in the settings drawer.

Audio (Windows)
OmniMIDI via KDMAPI, if installed (best for black MIDI)
Otherwise the Windows MIDI mapper (Microsoft GS Wavetable Synth)
On macOS and Linux the visuals work but audio is silent
SoundFonts

Click Load SF2… to play through a SoundFont with the built-in synth (MeltySynth + NAudio, Windows only). Use OmniMIDI / system switches back.

The built-in synth is software-rendered and capped at 256 voices, so very dense black MIDIs will sound thinner than OmniMIDI. For those, load the SF2 in OmniMIDI instead.

Renderer: MIDITrail+

Open Settings (☰) → RENDERER → MIDITrail+ (the default is Classic). It is a CPU port of the look of the Zenith "MIDITrail++" render plugin.

Camera presets: Far, Medium, Close, Top, Perspective, Very Close
FOV, tilt, turn, spin, X/Y/Z offsets, render distance forwards/backwards, vertical notes
3D keyboard with key tilt/press, first/last key, same-width or piano-layout notes, note width ratio
Keyboard clips notes, tint/size change on hit, additive note aura (ring image or soft glow)
Fall time (DISPLAY section) sets how many seconds fit in 14 world units, so a longer render distance shows more time
Options are saved to miditrail_plus.json next to the exe

Not ported from the plugin: 3D box notes, strength-from-velocity, per-track left/right color gradients, custom aura images, named profiles.

Project layout
ZarthBlack/
├── Midi/        MidiLoader.cs (SMF parser, tempo map, SMPTE, .gz/.zip), MidiSong.cs
├── Audio/       Player.cs (transport clock + feeder thread), MidiOut.cs (KDMAPI/winmm), SfOut.cs (SF2 synth)
├── Rendering/   NoteView.cs (CPU rasteriser), TrailRenderer.cs, TrailSettings.cs, Palettes.cs
├── Assets/      piano, background, note and aura textures
├── MainWindow.axaml(.cs), TrailPanel.cs, ColorsWindow.cs   UI
└── ZarthBlack.csproj
Limitations
Color is per MIDI channel; overlapping notes on the same key are clipped for drawing (audio is untouched)
Memory use is roughly 16–20 bytes per note event while loading, so files with 20M+ events need several GB of RAM
Not implemented: .xz / .7z / .rar, density graphs, bloom/glow, video rendering
License

Released under the MIT License.

Uses Avalonia, MeltySynth and NAudio, all MIT-licensed. The MIDITrail+ renderer ports the look of the Zenith "MIDITrail++" render plugin; see that project for its own terms.
