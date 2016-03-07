Welcome to the Fabla2 wiki!

Note that this page (just like all wikis..?) is outdated now. See the Fabla2 issues and 
http://openavproductions.com/fabla2 for updates!
___

You probably want to look at http://openavproductions.com/fabla2.
If you are actually here to discuss Fabla 2.0, then you're in the right place!

# Fabla 2.0 Road Map
- Fabla2 is currently in alpha testing - and is not recommended for users.
- Fabla2 will enter beta testing, at which point power users can get involved
- After beta testing is complete, a release announcement will be made for Fabla2.

# Progress reports
## UI Features
- :white_check_mark: UX workflow design to aid live-performance
- :white_check_mark: Easy preview and load of samples (plays on click in SOFD)
- :white_check_mark: Sample loading pane for browsing samples
  - :white_check_mark: Parent folder button (SOFD used)
  - :white_check_mark: Preset saving / loading
  - :white_check_mark: Last used auto-opens
- :white_check_mark: Pad Visual Feedback
  - :white_check_mark: Pad play / stop events
  - :white_check_mark: Pad Mute Group
  - :white_check_mark: Trigger Mode (Gated / One-Shot)
  - :white_check_mark: Sample switch type (Single,Velocity,Round-Robin)
  - :white_check_mark: Layer names
  - :white_check_mark: Layer play button
  - :white_check_mark: Layer velocity ranges
  - :white_check_mark: Last played layer
- :white_check_mark: Sample Visual Feedback
  - :white_check_mark: Waveform display
  - :white_check_mark: Name
  - :white_check_mark: Frames / duration
  - :white_check_mark: : Velocity Ranges
  - :white_check_mark: Gain
  - :white_check_mark: Pan
  - :white_check_mark: Pitch
  - :white_check_mark: Start-point
  - :white_check_mark: ADSR State
  - :white_check_mark: Filter State

## DSP Features
- :white_check_mark: AuxBus feature, routes audio to host DAW
- :white_check_mark: LV2 Atom communication framework in place
- :white_check_mark: LV2 Atom UI->DSP messages implemented with clean code
- :white_check_mark: LV2 Atom DSP->UI messages with UI state replies
- :white_large_square: Zipper filters for gain/pan
- :white_check_mark: 16 pads, 4 banks
- :white_check_mark: Worker thread sample loading
- :white_check_mark: Resampling files of non-native sample-rate
- :white_check_mark: LV2 State Save / Restore
  - :white_check_mark: Bank / Pad / Layer data written on save()
  - :white_check_mark: Bank / Pad / Layer data back in effect after restore()
  - :white_check_mark: LV2 requiredFeature state:makePath (for portable presets)


#### Pad Features
- :white_check_mark: FX per sample
  - :white_check_mark: 1x Dynamic Filter
  - :white_check_mark: Filter switch modes (High/Low/Band-pass + Resonance)
- :white_check_mark: Stereo and Mono samples
- :white_check_mark: Panning per sample
- :white_check_mark: Gain per sample
- :white_check_mark: Multi-Samples per Pad
  - :white_check_mark: Single Sample playback
  - :white_check_mark: Velocity layered playback
  - :white_check_mark: Round Robin playback
- :white_check_mark: High-quality resample playback (Cubic 4-point Hermite-curve, -42dB AA)
- :white_check_mark: Mute groups
- :white_check_mark: Off-By groups
- :white_check_mark: Trigger modes (one-shot, MIDI-gated)
- :white_check_mark: Adjustable start time
- :white_check_mark: Adjustable end time


### Wishlist (Probably 2.1)
#### Master features
- :white_large_square: Master FX
  - :white_large_square: Filters
  - :white_large_square: Bitcrush / SampRate Reduction
  - :white_large_square: Distortion
  - :white_large_square: Expansion / Limiting
  - :white_large_square: 4-band parametric EQ

#### Pad Features
- :white_large_square: Renaming pads / Samples (Needs a lot of AVTK text input work)
- :white_large_square: FX *send* for Reverb / Delay busses
- :white_check_mark: FX per sample
  - :white_large_square: 2nd Filter (Switchable High/Low/Band-pass with Resonance)
  - :white_large_square: Bitcrushing, Samplerate reduction
  - :white_large_square: Distortion
  - :white_large_square: Equalizer (4 band parametric)
  - :white_large_square: Time-Stretching with pitch constant
  - :white_large_square: Content dependant pitch/stretch (melodic / percussive)
- :white_large_square: Velocity mappings
  - :white_large_square: Playback Volume
  - :white_large_square: Sample start position
  - :white_large_square: ADSR Attack
  - :white_large_square: Filter Cutoff ([details](https://github.com/harryhaaren/openAV-Fabla/issues/36#issuecomment-65944670))
- :white_check_mark: Drag-N-Drop support *inside* AVTK (eg Sample from one Pad to another)

#### UI
- :white_large_square: LV2 Extension / Options so presets can be included in UI
- :white_large_square: Entire UI resize: this can be a bit tricky, but perhaps. I'll check it out.
- :white_large_square: AVTK DnD with type identifier for re-arranging pads.
- :white_large_square: Drag-N-Drop from file browser (Needs PUGL X11 DnD to be implemented)
- :ballot_box_with_check: Performance Mode
  - :white_check_mark: Initial mockups and design
  - :white_large_square: Details of graphics
  - :white_large_square: User discussion / testing

#### Master Bus
- :white_large_square: AuxBus returns
- :white_large_square: AuxBus FX
  - :white_large_square: Reverb: Time, Damping parameters (Roomy, 100% wet AuxBus)
  - :white_large_square: Delay: Time, Volume and Feedback (Della, 100% wet AuxBus)

#### DSP
  - :white_large_square: Ring Modulation: [see here for details](https://github.com/harryhaaren/openAV-Fabla/issues/36#issuecomment-65942480).
  - :white_large_square: Retrigger ([Refactor style](https://cloud.githubusercontent.com/assets/106664/5331813/dfe8f690-7e32-11e4-88ad-ff2baae1f8ad.png)).
  - :white_large_square: Control groups (like mute-groups)
  - :white_large_square: Velocity curve for note-on events: [details](https://github.com/harryhaaren/openAV-Fabla/issues/36#issuecomment-67737212)
  - :white_large_square: Loads "drum-loop" samples, with auto-slicing (aubio onset)
  - :white_large_square: Time-Stretching maintaining pitch: per Sample (offline, rubberband)