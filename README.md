Open-Source Audio Plugins & Apps
================================

A list of open source audio software projects (Apps, Plugins, Libraries and other resouces). The intent of this list is to catalog open-source audio apps, plugins (VSTs etc) or other resources which are either fully featured or are useful examples which have non-trivial features.

https://openaudio.webprofusion.com

<details>
<summary>Table of Contents</summary>

<ul>
	<li><a href="#audio-plugins">Audio Plugins</a></li>
	<li><a href="#collections">Collections</a></li>
	<li><a href="#audio-apps">Audio Apps</a></li>
	<li><a href="#software-development-libraries">Software Development Libraries</a></li>
	<li><a href="#code-samples">Code Samples</a></li>
	<li><a href="#open-data-resources">Open Data Resources</a></li>
</ul>
</details>

<details>
<summary>Contributing links</summary>

To contribute new links, fill out our issue template and the change will be prepare automatically and reviewed by an editor: https://github.com/webprofusion/OpenAudio/issues 
</details>

Audio Plugins
-------------

| Plugin | Description | Type | Framework |
| --- | --- | --- | --- |
| [3HSPlug](https://github.com/src3453/3HSPlug) | GM/GS Compatible Multi-timbal 8-operator FM/PCM Syntheizer, uses 3HS88PWN4 (Fantasy sound chip) to make sound. | Effect | JUCE |
| [8ridgelite](https://github.com/JamesStubbsEng/8ridgelite) | 8 string guitar virtual instrument | Instrument | JUCE |
| [ADLplug](https://github.com/jpcima/ADLplug) | FM Chip Synthesizer — OPL & OPN | Instrument | JUCE |
| [ÆLAPSE](https://github.com/smiarx/aelapse) | ÆLAPSE is a delay and reverb plugin. The delay is based on tape-delay mechanisms, while the reverb is inspired by (but not limited to) spring reverbs. | Effect | JUCE |
| [Aeolus](https://github.com/Archie3d/aeolus_plugin) | Pipe organ emulator using additive synthesis as a VST, AU, or CLAP plugin (or a stand-alone executable) | Instrument | JUCE |
| [air](https://github.com/Planetary-Records/air-synth) | Free, open-source Windows VST3 rack synthesizer with effects, drum sampling and editable MIDI patterns. Early alpha; expect bugs. Manual use works offline. Optional GPT features require a compatible paid ChatGPT subscription. Feedback and contributions welcome. | Instrument | JUCE |
| [Airwindows](https://github.com/airwindows/airwindows) | Various small and experimental effect plugins | Instrument | N/A |
| [ALIAS](https://spacekidlabs.com/tools/alias) | Aliasing synth: saw harmonics fold back at a virtual sample rate that moves with an envelope, LFO, velocity and mod wheel. Fixed or Tracked rate, tilt, stereo spread, low-pass filter, Poly/Mono/Legato. MTS-ESP tuning, 12 presets, VST3/CLAP/AU, GPL-3.0. Source: https://github.com/SpacekidLabs/alias | Instrument | NIH-Plug |
| [Ambience](https://github.com/OTODESK4193/Ambience1.0.1) | Ambience is a high-quality, open-source algorithmic reverb VST3 plugin built on a 16-channel Feedback Delay Network (FDN) architecture. | Effect | JUCE |
| [ampli-Fe](https://github.com/antonok-edm/ampli-Fe) | Cross-platform VST2 plugin written in Rust | Misc | Rust VST |
| [amsynth](https://github.com/amsynth/amsynth) | Analog-modelling (virtual analog) synthesizer | Instrument | GTK |
| [AnalogChannel](https://github.com/FilTer87/VST-AnalogChannel) | AnalogChannel is a VST3 channel strip plugin designed for mixing engineers who demand fast and characterful results in their workflow. | Effect | JUCE |
| [ANATOMY](https://github.com/OTODESK4193/ANATOMY) | ANATOMY is a high-performance, open-source VST3 plugin that performs Transient/Tonal audio separation using a cos² crossfade algorithm, routing each component through its own independent multi-effect chain. | Effect | JUCE |
| [andes](https://github.com/artfwo/andes) | Sound synthesiser plugin based on Perlin noise | Instrument | JUCE |
| [Argotlunar](https://github.com/mourednik/argotlunar) | Real-time delay-line granulator | Effect | JUCE |
| [Audible Planets](https://github.com/gregrecco67/AudiblePlanets) | An expressive, quasi-Ptolemaic semi-modular synthesizer | Instrument | JUCE |
| [Audio Effects](https://github.com/juandagilc/Audio-Effects) | Plugins implemented from the explanations in the book “Audio Effects: Theory, Implementation and Application” | Effect | JUCE |
| [Audio2MIDI](https://github.com/awesomeAE/audio2midi) | Local audio-to-MIDI transcription for recordings and full mixes, with per-instrument MIDI export. macOS VST3 and AU plugin built with JUCE. Plugin source: AGPL-3.0. Requires a separate download of MuScriptor model weights (CC BY-NC 4.0, non-commercial). | Misc | JUCE |
| [Autokit](https://github.com/Hornfisk/autokit) | A sample-based drum machine plugin that scans your library, classifies oneshots by type (kick, snare, hihat, etc.) using spectral analysis, and plots them on an interactive 2D map. Assign samples to pads, sequence with a Digitakt-style step sequencer, and randomize kits with dice. | Instrument | NIH-Plug |
| [Automatic Double Tracking](https://github.com/SpotlightKid/adt) | [Automatic double tracking](https://en.wikipedia.org/wiki/Automatic_double_tracking) (not only) for vocals. | Effect | DPF |
| [Axiom](https://github.com/monadgroup/axiom) | Axiom is an extremely flexible node-based realtime audio synthesizer. It was originally designed for size-constrained environments such as PC intros in the demoscene, but is entirely open source and is becoming an excellent free tool for any musician. | Instrument | N/A |
| [Badoom](https://github.com/termez19/badoom) | Kick drum synth for macOS (VST3, CLAP, Standalone): pitch and volume envelopes you draw, saturation, clipper, filter and snapshots. | Instrument | JUCE |
| [BeatCrafter](https://github.com/innermost47/beatcrafter) | Intelligent MIDI Drum Pattern Generator VST3 - Proof of Concept | Effect | JUCE |
| [Beatrice 2](https://github.com/prj-beatrice/beatrice-vst) | [Beatrice 2](https://prj-beatrice.com/) is free, lightweight, and ultra-low latency real-time voice quality conversion VST3 plugin. | Effect | N/A |
| [Bespoke](https://github.com/awwbees/BespokeSynth) | Node-based modular synth with live coding | Instrument | JUCE |
| [BinAural VST](https://github.com/twoz/binaural-vst) | Mono-to-stereo plugin that positions sound in a 3D space using Head-Related Transfer Functions | Effect | JUCE |
| [BIRD](https://spacekidlabs.com/tools/bird) | Physical modelling synth: eight exciters (plucks, bows, grains, dust…) striking two coupled bodies (string, tube, plate, membrane, bell, crystal). MTS-ESP tuning, VST3/CLAP, GPL-3.0. Source: https://github.com/SpacekidLabs/bird-synth | Instrument | NIH-Plug |
| [BiRR](https://github.com/odoare/BiRR) | BiRR (and her ambisonic sister AmbiRR) are room simulators that accurately emulate the sound produced by two monophonic and omnidirectionnal sources perceived by a listener in a rectangular (2D) or parallelepipedic (3D) room. The dimensions (x,y,z) of the room can be adjusted, as well as the source and listener positions. The generated stereo output can simulate different microphone positions (XY, MS, with different angles), or a binaural receiver. | Effect | JUCE |
| [BitrotX Crush](https://bradan.ca/projects/bitrotx.html) | A plugin that reduces the sample rate of audio (i.e., a bitcrusher). | Effect | DPF |
| [BitrotX Repeat](https://bradan.ca/projects/bitrotx.html) | A plugin that repeatedly replays the last beat upon activation. | Effect | DPF |
| [BitrotX Reverser](https://bradan.ca/projects/bitrotx.html) | A plugin that plays audio backwards upon activation. | Effect | DPF |
| [BitrotX Tapestop](https://bradan.ca/projects/bitrotx.html) | A plugin that simulates the spindown of a tape upon activation. | Effect | DPF |
| [Biztortion](https://github.com/killbizz/Biztortion) | Modular distortion plugin for VST-based hosts made with C++ and JUCE framework. | Effect | JUCE |
| [BlackBird](https://khrykin.github.io/BlackBird) | Analog-inspired software synth with its own voice | Instrument | JUCE |
| [Blackheart](https://github.com/sachhm/Blackheart) | Audio effect plugin combining analog-style octave fuzz with chaotic digital pitch-shifting and modulation. Designed for heavy, downtuned guitar and experimental sound design. | Effect | JUCE |
| [blocks](https://github.com/dan-german/blocks) | Polyphonic modular synth | Instrument | JUCE |
| [BORIS Granular Station](https://glesdora.github.io/boris-granular-station/) | A live-input granular plugin | Effect | JUCE |
| [Breathalyzer](https://github.com/bgunnison/breathalyzer) | Breathalyzer is a VST3 instrument that turns MIDI notes into playable breath-and-voice gestures. It is not a sample player and not a speech synthesizer. The design goal is a compact expressive instrument whose mouth color, noise, growl, and vowel motion can all be performed from a small control surface. | Instrument | VSTGUI |
| [C1Bitcrusher](https://github.com/datajake1999/C1Bitcrusher) | Experimental and accurate bit reduction | Effect | N/A |
| [C99Clip](https://github.com/ihateemoji/C99Clip) | Minimal, low-CPU soft clipper CLAP plugin written in C99, built to work with Bitwig Studio. Linux-only (requires X11). | Effect | N/A |
| [C99Euclid](https://github.com/ihateemoji/C99Euclid) | It is a very simple Euclidean sequencer in the style of my goniometer C99Gonio. As it is a more complex plugin, it is still in the work-in-progress state; however, I have been successfully using it on my end without any issues at this stage. | Misc | N/A |
| [C99Gonio](https://github.com/ihateemoji/C99Gonio) | Minimal, low-CPU goniometer CLAP plugin written in C99, built to work with Bitwig Studio. Linux-only (requires X11). | Misc | N/A |
| [Calf Studio Gear](https://github.com/calf-studio-gear/calf) | Many LV2 and Jack audio plug-ins | Effect | GTK |
| [Cardinal](https://github.com/DISTRHO/Cardinal/) | Virtual modular synthesizer plugin | Instrument | DPF |
| [CChorus](https://github.com/SpotlightKid/cchorus) | A versatile stereo chorus, multi-format audio effect plugin | Effect | DPF, Faust |
| [CetoneSynthLight](https://github.com/AnClark/CetoneSynthLight) | CetoneSynthLight is a light-weight polyphonic synthesizer by Neotec Software. It aims to give you a light but professional synthesizer experience. Originally written by [René Jeschke](https://github.com/rjeschke). | Instrument | DPF |
| [Chartchotic](https://github.com/noahbaxter/chartchotic) | Chartchotic is a VST3/AU plugin that visualizes MIDI as rhythm game highways -- Clone Hero, YARG, and Rock Band style. Preview your charts in real time as you write them. | Misc | JUCE |
| [Chorus Ex Machina](https://github.com/peastman/ChorusExMachina) | Physically modelled chorus synthesizer | Instrument | NIH-Plug |
| [CHOW](https://github.com/jatinchowdhury18/CHOW) | Maximally truculent distortion effect | Effect | JUCE |
| [Classic Master Limiter RE-01](https://github.com/AnClark/ClassicMasterLimiter-RE01) | Classic Master Limiter RE-01 is a reverse-engineered recreation of Kjaerhus Audio's Classic Master Limiter, a 32-bit Delphi VST2 mastering limiter from the early 2000s. | Effect | DPF |
| [Classic Reverb RE-02](https://github.com/AnClark/ClassicReverb-RE02) | Classic Reverb RE-02 is a reversed engineering of Kjaerhus Classic Reverb, a studio-quality free reverb plugin. It is a variant of [Classic Reverb RE-04](https://github.com/AnClark/ClassicReverb-RE04). They have the same controls, but RE-02 has a different timbre. | Effect | DPF |
| [Classic Reverb RE-03](https://github.com/AnClark/ClassicReverb-RE03) | Classic Reverb RE-03 is a reversed engineering of Kjaerhus Classic Reverb, a studio-quality free reverb plugin. It is a variant of [Classic Reverb RE-04](https://github.com/AnClark/ClassicReverb-RE04), with a different flavor of sound style and controls | Effect | DPF |
| [Classic Reverb RE-04](https://github.com/AnClark/ClassicReverb-RE04) | Classic Reverb RE-04 is a reversed engineering of Kjaerhus Classic Reverb, a studio-quality free reverb plugin. It sounds professional, with a flavor of vintage reverb, suitable for many applications from vocals to instruments. | Effect | DPF |
| [Cloud Seed](https://github.com/ValdemarOrn/CloudSeed) | Algorithmic reverb for emulating huge, endless spaces and modulated echoes | Effect | N/A |
| [CloudReverb](https://github.com/xunil-cloud/CloudReverb) | This is an audio plugin for algorithmic reverb. The algorithm is borrowed from [CloudSeed VST](https://github.com/ValdemarOrn/CloudSeed/tree/legacy-v1) by Valdemar Erlingsson. | Effect | JUCE |
| [CMBNEX](https://github.com/KaixoCode/CMBNEX) | CMBNEX Is a 4 oscillator VST3 synth with a unique tuneable 2 dimensional waveshaper and 3 combiners that use several algorithms to combine incoming signals. All parameters have 4 slots for internal modulation from several modulation sources like envelopes, LFOs, and macros | Instrument | VSTGUI |
| [Cocoa Delay](https://github.com/tesselode/cocoa-delay) | Warm and lively delay | Effect | WDL-OL |
| [Comp](https://github.com/DawidKwaskiewicz/Comp) | Compressor+expander (downward+upward) VST with curve display created with JUCE | Effect | JUCE |
| [Comprez](https://github.com/AnClark/Comprez) | Comprez is a simple but fast, versatile compressor plug-in. It's ready to give you a special compressor experience you may never have before. Although there are only 4 controllers currently, it does not limit your creation. | Effect | DPF |
| [Convolver](https://github.com/teragonaudio/Convolver) | Impulse-response reverb | Effect | JUCE, VSTGUI |
| [CrushClone](https://github.com/doxiedevops/CrushClone) | A faithful recreation of the legendary CamelCrusher multi-effect plugin | Effect | JUCE |
| [cStop](https://github.com/calgoheen/cStop) | Tape stop | Effect | JUCE |
| [CtrlrX](https://github.com/damiensellier/CtrlrX) | CtrlrX is an enhanced version of Roman Kubiak's CTRLR. CtrlrX can control any MIDI-enabled hardware, synthesizers, drum machines, samplers, effects and more. | Misc | JUCE |
| [Curvessor 2](https://github.com/unevens/Curvessor) | [Curvessor](https://www.unevens.net/curvessor.html) is an audio plug-in that implements a dynamic range processor in which the response curve of each channel is an automatable spline. | Effect | JUCE |
| [DAFx19-Gamelanizer](https://github.com/lukemcraig/DAFx19-Gamelanizer) | Accompanying material for the paper 'A Real-Time Audio Effect Plug-In Inspired by the Processes of Traditional Indonesian Gamelan Music' | Effect | JUCE |
| [Darvaza](https://github.com/igorski/darvaza) | Darvaza is a VST/AU plug-in which provides a gating effect. The gate can use different waveforms and its speed is individually controllable across channels. The gates oscillators are synchronized to the host tempo and time signature. | Effect | VSTGUI |
| [DCOffsetter](https://github.com/wheatBread1306/DCOffsetter) | DCOffsetter - DC Offset Audio Plugin allows you to adjust the direct current (DC) component of audio signals by adding DC offset (bias) to the audio signal. It provides independent bias control for left and right stereo channels, supporting various audio processing applications from fine adjustments to significant modifications. | Effect | JUCE |
| [Delirion](https://github.com/igorski/delirion) | A VST audio plugin that is a multi-band doppler shifter with band specific distortion and reverberation effects. The less scientific and more romantic definition is that it makes any incoming audio sound like remembered in a fever dream | Effect | JUCE |
| [Dexed](https://github.com/asb2m10/dexed) | DX7 FM plugin synth | Instrument | JUCE |
| [DF JPverb](https://github.com/SpotlightKid/dfjpverb) | A lush algorithmic reverb designed to sound great with synthetic sound sources, built with DPF and based on FAUST library demo code | Effect | DPF |
| [DF Zita Rev1](https://github.com/SpotlightKid/dfzitarev1) | A feedback-delay-network reverb plugin built with [DPF](https://github.com/DISTRHO/DPF) and based on a [FAUST](https://faust.grame.fr/) library demo | Effect | DPF |
| [Digits](https://github.com/LouisGorenfeld/DigitsVst) | Phase-distortion synth inspired by Casio CZ series | Instrument | VSTGUI |
| [Disflux](https://github.com/Dimethoxy/Disflux) | Disflux is a free and open-source phase dispersion effect designed to add insane amounts of punch, depth, and character to your sound. | Effect | JUCE |
| [Distrho glBars](https://github.com/DISTRHO/glBars) | OpenGL bars visualization plugin (as seen in XMMS and XBMC/Kodi) adapted from jack_glbars | Effect | DPF |
| [Distrho Juice Plugins](https://github.com/DISTRHO/JuicePlugins) |  | Misc | DPF |
| [Distrho Kars](https://github.com/DISTRHO/Kars) | Simple karplus-strong plucked string synth based on the karplong DSSI example synth | Instrument | DPF |
| [Distrho Mini-Series](https://github.com/DISTRHO/Mini-Series) | Collection of small plugins based on LOSER-Dev Plugins | Effect | DPF |
| [Distrho MVerb](https://github.com/DISTRHO/MVerb) | DPF-based version of MVerb | Effect | DPF |
| [Distrho ndc Plugs](https://github.com/DISTRHO/ndc-Plugs) | DPF-based versions of some of ndc Plugs | Effect | DPF |
| [Distrho Nekobi](https://github.com/DISTRHO/Nekobi) | Simple single-oscillator synth based on Roland TB-303 | Instrument | DPF |
| [Distrho ProM](https://github.com/DISTRHO/ProM) | Music-visualizer plugin based on projectM | Effect | DPF |
| [Dragonfly Reverb](https://github.com/michaelwillis/dragonfly-reverb) | Hall-style reverb based on Freeverb3 algorithms | Effect | DPF |
| [Drops](https://github.com/clearly-broken-software/drops) | Single file audio player | Instrument | DPF |
| [Drummock](https://github.com/ameyakakade/drummock) | Drum sampler plugin with retro pitch shifting and hard clipper. Just drag and drop to load samples and start playing. | Instrument | JUCE |
| [DSP4Guitar](https://github.com/GizzZmo/DSP4Guitar) | A professional-grade, multi-effect VST3/AU plugin built with the JUCE framework, wrapped in a full cyberpunk / Matrix-terminal aesthetic | Effect | JUCE |
| [DtBlkFx](https://codeberg.org/skullzy/DtBlkFx) | DtBlkFx is a Fast-Fourier-Transform (FFT) based VST plug-in | Effect | VSTGUI |
| [Dubli](https://dubli.app/) | Free, open-source real-time monophonic voice-to-MIDI utility. Alpha releases provide VST3 for Windows x64 and Apple Silicon macOS, AU for Apple Silicon macOS, and a standalone app. AGPL-3.0. Source: https://github.com/Livvux/dubli | Misc | JUCE |
| [Element](https://github.com/kushview/Element) | Advanced Audio Plugin Host | Misc | JUCE |
| [EP-MK1](https://github.com/MikeMorenoDSP/EP-MK1) | EP-MK1 is a real-time physical model of an Electric Piano built using Pure Data and Camomile. | Instrument | N/A |
| [Eurorack](https://github.com/VCVRack/AudibleInstruments) | Diverse set of physical modeling sources, organic processors, wavetable oscillators, waveshapers, granular synths, and utility modules | Misc | N/A |
| [Farbrausch V2 Synthesizer System, Revived](https://github.com/EZForever/Viruz2) | Fork of the original V2 codebase, including libv2, synth plugins and more, all with x64 support. | Instrument | N/A |
| [FaustSynth](https://github.com/ZhiyuAlexZhang/FaustSynth) | Monophonic synthesizer built with the Faust programming language | Instrument | Faust, JUCE |
| [FAX](https://spacekidlabs.com/tools/fax) | Fax line effect: turns your sound into a 1-bit black-and-white picture, sends it down a simulated fax or phone line as real fax tones, prints it on thermal paper and plays back what printed. Dither, Resolution, Line noise, Dropouts, Skew and Paper feed, stereo, 14 presets. VST3/CLAP/AU, GPL-3.0. Source: https://github.com/SpacekidLabs/fax | Effect | NIH-Plug |
| [Feral](https://github.com/jmcgill-public/feral) | Free dirt pedal dedicated to Jimothy | Effect | JUCE |
| [FILT-R](https://github.com/tiagolr/filtr) | FILT-R is a cross-platform filter modulator based on plugins like ShaperBox and FilterShaper. It is the second version of [FLTR-1 JSFX](https://github.com/tiagolr/tilr_jsfx?tab=readme-ov-file) | Effect | JUCE |
| [Fire](https://github.com/jerryuhoo/Fire) | This is a multi-band distortion plugin [『Fire』](https://www.bluewingsmusic.com/fire.html). | Effect | JUCE |
| [Flappy Chord](https://github.com/odoare/FlappyChord) | Flappy Chord is a simple prototype of musical game that reimagines the classic "Flappy Bird" formula as a fun tool for learning music. The bird is controlled by playing notes and chords on a connected MIDI keyboard. | Effect | JUCE |
| [Floe](https://github.com/floe-audio/Floe) | Sample library platform with a simple, powerful interface | CLAP, VST3, AU | Instrument | N/A |
| [Flutterbird](https://github.com/tesselode/flutterbird) | Simple pitch fluctuation | Effect | iPlug2 |
| [FOGPAD](https://github.com/igorski/fogpad) | [FogPad](https://www.igorski.nl/download/fogpad) is a multichannel reverb effect with a little twist: instead of aiming to recreate a large amount of acoustic spaces, FogPad provides a murky nebula of frozen thoughts, recollecting long forgotten events. The reflections can be bent and transformed through use of its fully automatable parameters. | Effect | VSTGUI |
| [FreeEQ8](https://github.com/GareBear99/FreeEQ8) | FreeEQ8 is a professional-grade, free and open-source 8-band parametric EQ plugin for macOS, Linux, and Windows. | Effect | JUCE |
| [Frequalizer](https://github.com/ffAudio/Frequalizer) | Frequalizer is a 6-band EQ with integrated analyzer | Effect | JUCE |
| [Fuzz Ball](https://github.com/fake-industries/fuzzball) | Fuzz effect written in Rust | Effect | Rust VST |
| [FxBox](https://github.com/marc365/FxBox) | Real-time multi-loop processor editor for the Amiga range of computers m68k-amigaos >= 1.3. | Effect | N/A |
| [Gain Booster](https://github.com/Moebytes/Gain-Booster) | Gain Booster is a VST/AU plugin for gain control, panning, and some LFO modulation. | Effect | JUCE |
| [GainPlugin](https://github.com/satelllte/GainPlugin) | (Experimental) VST/AU audio plugin example based on JUCE with React-JUCE for UI. | Misc | JUCE, React-JUCE |
| [GamepadMidi](https://github.com/Tronhjem/GamepadMidiVST) | Reads gamepad and joystick input via SDL3 and outputs MIDI CC messages. Each button, axis, and hat on the connected controller gets its own row in the UI where you can configure the target CC number and the output value range (min/max within 0–127). | Misc | JUCE |
| [Gammou](https://github.com/aliefhooghe/Gammou) | Gammou is a polyphonic modular sound synthesizer that be run as VST or standalone on Linux and Windows. | Instrument | N/A |
| [GATE-12](https://github.com/tiagolr/gate12) | GATE-12 is a cross-platform envelope generator for gate/volume control inspired by plugins like GrossBeat and ShaperBox. It is the second version of [GATE-1](https://github.com/tiagolr/gate1) rebuilt from scratch using the JUCE framework. | Effect | JUCE |
| [GENDY](https://spacekidlabs.com/tools/gendy) | Synth after Xenakis's dynamic stochastic synthesis: a band-limited random-walk breakpoint oscillator, plus a second oscillator for FM/PM/phase distortion. MTS-ESP tuning, VST3/CLAP, GPL-3.0. Source: https://github.com/SpacekidLabs/gendy | Instrument | NIH-Plug |
| [Grace](https://github.com/s-oram/Grace) | [Grace](http://onesmallclue.com/plugin/grace/) is Sampler VST Plugin for Windows | Instrument | N/A |
| [Granular Drums](https://spacekidlabs.com/tools/granular-drums) | Granular drum sampler: turns any recording into a 16-pad kit with per-pad grains, envelope and filter, a 16-step sequencer, and MIDI/WAV drag-out. VST3/CLAP, MIT. Source: https://github.com/SpacekidLabs/granular-drums | Instrument | JUCE |
| [Gripverb](https://github.com/ashaydave/Gripverb) | Gripverb is an implementation of a Schroeder reverb (4 all-pass filters into 8 comb filters) in JUCE. | Effect | JUCE |
| [Grisey](https://github.com/ZhiyuAlexZhang/Grisey) | Free, open-source metering suite: LUFS loudness (EBU R 128), true peak, spectrum, spectrogram and goniometer in one window | Effect | JUCE |
| [GroovOliou](https://github.com/oliou/GroovOliou) | Simple drum sample player that easily browses a long list of samples. | Instrument | JUCE |
| [GuitarD](https://github.com/TobiasKozel/GuitarD) | It's a basic multi effects processor which follows a node based approach. It's fairly unstable and experimental but contains most of the important features. | Effect | iPlug2 |
| [Gverb/Gigaverb](https://github.com/v7b1/gigaverb) | Reverb | Effect | VSTGUI |
| [Hammer & Meißel](https://github.com/Mrugalla/Hammer-and-Meiszel) | Hammer & Meißel is a keytracked polyphonic modal filter (and more). | Instrument | JUCE |
| [Hand Control](https://github.com/Cookseyyyyyy/hand-control-vst) | Hand-tracking VST3/AU plugin - port of OSCHandcontrol with per-hand mappable DAW params | Misc | JUCE |
| [Harpejji-VST](https://github.com/ABSounds/Harpejji-VST) | VST plugin is a virtual instrument that emulates the sound of an Harpejji, created as my Bachelor's thesis project using physical modeling synthesis techniques. | Instrument | JUCE |
| [Helm](https://github.com/mtytel/helm) | Polyphonic synth with lots of modulation | Instrument | JUCE |
| [hexter](https://github.com/smbolton/hexter) | Yamaha DX7 modeling FM synth for DSSI | Instrument | DPF |
| [HiLoFilter](https://github.com/teragonaudio/HiLoFilter) | Simple hipass/lopass filter controlled with a single knob | Effect | JUCE |
| [Homecorrupter](https://github.com/igorski/homecorrupter) | Homecorrupter is a VST/AU plug-in which allows the reduction of sample rate, bit depth and playback speed of any incoming audio, on the fly. | Effect | VSTGUI |
| [Hue](https://github.com/bljustice/hue) | Mixes various noise types into the audio signal | Effect | Rust VST |
| [HybridReverb2](https://github.com/jpcima/HybridReverb2) | HybridReverb2 is a convolution-based reverberation effect which combines the superior sound quality of a convolution reverb with the tuning capability of a feedback delay network. | Effect | JUCE |
| [Intellectual Gate](https://github.com/CoconutAudio) | Plugin that lets you remove drum bleed without compromising punch. | Effect | JUCE |
| [INTERSECT](https://github.com/tucktuckg00se/INTERSECT) | INTERSECT is a sample slicer instrument plugin (VST3/AU/Standalone) with multi-sample sessions, per-slice locking, slice note ranges, multiple time/pitch algorithms, and MIDI-triggered slice playback. | Instrument | JUCE |
| [IR: LV2 Convolution Reverb](https://git.hq.sig7.se/ir.lv2.git) | NOTE : Please kindly recheck, i think this also use LV2 , which i think could be added to dropdown | Effect | GTK |
| [IV-X Delay](https://github.com/qbroquetas/IV-XDelay) | IV-X Delay is a delay effect modelled after a renowned vintage tape recorder. | Effect | JUCE |
| [jc303](https://github.com/midilab/jc303) | A Free Roland TB-303 Plugin for Windows, MacOS and Linux: VST2, VST3, LV2 and AU. A JUCE port of Open303 engine | Instrument | JUCE |
| [JS Inflator](https://github.com/Kiriki-liszt/JS_Inflator) | JS Inflator is a copy of Sonox Inflator. | Effect | N/A |
| [JS80P](https://github.com/attilammagyar/js80p) | JS80P is a MIDI driven, performance oriented, versatile, free and open source [synthesizer VST® plugin](https://en.wikipedia.org/wiki/Virtual_Studio_Technology) for Linux, Windows, and macOS. | Instrument | N/A |
| [JuceOPLVSTi](https://github.com/bsutherland/JuceOPLVSTi) | FM synth based on Yamaha OPL2/3 emulation from DOSBox | Instrument | JUCE |
| [Juno 6](https://sourceforge.net/projects/juno6/) | Roland Juno 6/60 Synthesizer | Instrument | N/A |
| [Just a Sample](https://github.com/BOBONA/Just-a-Sample) | Just a Sample is a powerful, modern audio sampler, with a focus on simplicity and ease of use. Best of all, it's free and open-source! I spent a lot of time on this project, and I think it will be a great addition to your plugin collection. | Effect | JUCE |
| [K-Meter](https://github.com/mzuther/K-Meter) | Implementation of a K-System meter according to Bob Katz’ specifications | Effect | JUCE |
| [keithhearne/VSTPlugins](https://github.com/keithhearne/VSTPlugins) | Collection of VST plugins | Effect | JUCE |
| [Key Repeat](https://michael-jan.github.io/key-repeat/) | Beat repeat sampler | Instrument | JUCE |
| [Kholors Station](https://github.com/QuentinFAIDIDE/KholorsStation) | Live, color-coded spectrogram of your DAW tracks in a single window. | Effect | JUCE |
| [KickMaker](https://github.com/teragonaudio/KickMaker) | Synth specifically to create kick-drum sounds | Instrument | VSTGUI |
| [Kirin Hypha](https://github.com/heyalohaloha/kirin_hypha) | Free, open-source PRE/POST metering plugin. Put PRE before a processing chain and POST after it to see what changed (loudness, true peak, crest, spectrum, stereo, drum hits), and switch between them at matched loudness or blind. A/B does the same for outboard gear on a hardware insert against a plug-in on one track. macOS AU/VST3/AAX, Windows VST3/AAX. GPL-3.0. | Effect | JUCE |
| [Kotoist](https://github.com/ales-tsurko/kotoist) | A VST plugin for live coding and algorithmic composition | Instrument | NIH-Plug |
| [LameVST](https://github.com/Iunusov/LameVST) | LameMP3 as an effect | Effect | N/A |
| [LIRA•8](https://github.com/MikeMorenoDSP/LIRA-8) | The Lira•8 is a digital attempt at emulating SOMA Lab's Lyra-8 signal flow and sound. | Instrument | JUCE |
| [Luftikus](https://github.com/lkjbdsp/lkjb-plugins/tree/master/Luftikus) | Luftikus is a digital adaptation of an analog EQ with fixed half-octave bands and additional high frequency boost. As an improvement to the hardware it allows deeper cuts and supports a keep-gain mode where overall gain changes are avoided. | Effect | JUCE |
| [Magical8bitPlug 2](https://github.com/yokemura/Magical8bitPlug2) | Old 8bit game console style synth | Instrument | JUCE |
| [MAIM](https://github.com/ArdenButterfield/Maim) | MAIM is an audio plugin that circuit bends MP3 and Opus encoders in real time, disrupting the control flow sending data down unexpected paths to create digital distortions. | Effect | JUCE |
| [master_me](https://github.com/trummerschlunk/master_me) | Automatic audio mastering plugin for live-streaming and internet radio stations. | Effect | DPF |
| [mda](https://sourceforge.net/projects/mda-vst/) | FX and virtual instruments for PC and Mac | Misc | N/A |
| [mda-plugins-juce](https://github.com/hollance/mda-plugins-juce) | JUCE implementations of the classic MDA audio plug-ins | Misc | JUCE |
| [MechanOdd](https://github.com/odoare/Mechanodd) | MechanOdd is a polyphonic physical-modelling synthesizer plugin (VST3/AU) built with JUCE | Instrument | JUCE |
| [Melodrumatic](https://github.com/usdivad/Melodrumatic) | Melodrumatic is an audio plugin that lets you "pitch-shift" via delay (i.e. the Doppler effect) to turn unpitched audio into melodies. Controllable via MIDI or mouse. | Effect | JUCE |
| [Microbiome](https://github.com/dsmaugy/microbiome) | Microbiome is a real-time audio effects plugin that uses delay lines and looping to create vibrant audio artifacts mimicking the nature of evolutionary biology. | Effect | JUCE |
| [MidiChords](https://github.com/markwilkins/midi-chord-reader) | Detect chord names from a MIDI track and display them in a scrolling window during track playback | Misc | JUCE |
| [Midiverb/Midiverb II emulator](https://github.com/thement/midiverb_emulator) | This is an emulator for the original Midiverb, Midifex and Midiverb II effect units made by Alesis. | Effect | JUCE |
| [Mika Micro](https://github.com/tesselode/mika-micro) | Simple subtractive synth | Instrument | WDL-OL |
| [Minaton-XT](https://github.com/AnClark/Minaton-XT) | Minaton - A monophonic, subtractive, beefy analogue style bass and lead synthesizer. Originally written by Nick Bailey (ThunderOx Software) ([@thunderox](https://github.com/thunderox/Minaton)) | Instrument | DPF |
| [mioSynth](https://github.com/YeshiNamkhai/mioSynth) | Simple way to build an orchestra for [Csound](https://csound.com/) and play your favorite melody. Run it in [Cabbage](https://cabbageaudio.com/), standalone, or as VST plugin within your own DAW. Listen to the [demo](https://github.com/YeshiNamkhai/mioSynth/blob/master/mioSynth_demo.mp3). | Instrument | N/A |
| [MixCompare](https://github.com/Jun-Murakami/MixCompare) | A professional audio plugin for DAW final stage mixing that provides instant switching between your work-in-progress mix and reference audio sources. Built with JUCE framework and modern web technologies. | Effect | JUCE |
| [Modal Synthesiser](https://github.com/crispinha/modal-synth) | This is a software synthesiser that uses modal synthesis, a physical modelling technique using banks of resonators to filter an exciter signal, to create sounds with a parametrically controlled frequency spectrum. This synthesiser is designed to allow for the composition and performance of spectral music, and it produces sounds with timbres similar to those of natural materials such as wood, metal, and glass. | Instrument | JUCE |
| [modEQ](https://github.com/tobanteAudio/modEQ) | EQ with modulation (VST3, AU) | Effect | JUCE |
| [MultiBandEQ](https://github.com/GiorgosChr/MultiBandEQ) | A multi-band equalizer audio plugin built with [JUCE](https://juce.com/) | Effect | JUCE |
| [Multiply and Replenish](https://github.com/CoconutAudio) | A neural vocal pitch editor that lets you create multiple instances of a vocal take and manipulate each differently to create realistic harmonies. Supports ARA. | Effect | JUCE |
| [Musializer Plugin](https://github.com/ameyakakade/musializer-plugin) | Spectrum visualizer plugin | Misc | JUCE |
| [MVerb](https://github.com/martineastwood/mverb) | Studio-quality reverb using the Dattorro’s figure-of-eight reverb structure | Effect | VSTGUI |
| [ndc Plugs](https://www.niallmoody.com/ndcplugs/plugins.htm) | VST plugins for Windows and OSX | Misc | VSTGUI |
| [NEL](https://github.com/Mrugalla/NEL-19) | NEL is a vibrato plugin. It uses a feed-forward delay to modulate the signal in pitch and time. Various modulators can be used to create all kinds of vibrato textures. | Effect | JUCE |
| [Neural Amp Modeler LV2](https://github.com/mikeoliphant/neural-amp-modeler-lv2) | Neural amplifier modeler, LV2 version of Steven Atkinson's NAM plugin | Effect | N/A |
| [Neural Resonator VST](https://github.com/rodrigodzf/NeuralResonatorVST) | This is a VST plugin that uses a neural network to generate filters based on arbitrary 2D shapes and materials. It is possible to use midi to trigger simple impulses to excite these filters. Additionally any audio signal can be used as input to the filters. | Effect | JUCE |
| [NeuralNote](https://github.com/DamRsn/NeuralNote) | NeuralNote is the audio plugin that brings state-of-the-art Audio to MIDI conversion into your favorite DAW. | Misc | JUCE |
| [Nine Strip](https://github.com/blablack/nine-strip) | A VST3/AU/LV2 channel strip plugin built with JUCE, incorporating classic Airwindows processing algorithms into a comprehensive mixing tool. | Effect | JUCE |
| [Niner](https://github.com/hyperfocusdsp/niner) | A three-layer synthesized kick drum plugin with a parallel 909-style clap voice. SUB sine, MID sine+noise, and a band-passed click TOP mix into a five-voice distortion palette, a tilt/low/notch master EQ, and a full master bus. | Instrument | NIH-Plug |
| [Ninjas 2](https://github.com/clearly-broken-software/ninjas2) | Sample slicer, rewrite of Ninjas | Instrument | DPF |
| [NotNotchFilter](https://github.com/teragonaudio/NotNotchFilter) | Performance-oriented filter designed to replace the mid-EQ found in a standard 3-band DJ mixer | Effect | JUCE |
| [OB-Xd](https://github.com/reales/OB-Xd) | Based on the Oberheim OB-X | Instrument | JUCE |
| [OBSIDIAN-Neural](https://github.com/innermost47/ai-dj) | 8 tracks, 8 AI models, 30 seconds of patience per loop. It occasionally hallucinates. Not a song generator — you still have to do the work. Stay human. | Instrument | JUCE |
| [OctaSine](https://github.com/greatest-ape/OctaSine) | VST2 frequency modulation synthesizer written in Rust | Instrument | Rust VST |
| [Odin2](https://github.com/TheWaveWarden/odin2) | Polyphonic Synth | Instrument | JUCE |
| [Orbital Bass Engine](https://github.com/tywr/orbital-bass-engine) | Bass guitar audio plugin that provides a complete signal processing chain designed specifically for bass guitar, featuring analog-modeled compression, vintage-style drive amplification, and a post-amp effects rack. | Effect | JUCE |
| [ORchestra](https://github.com/Tronhjem/ORchestra) | Powerful MIDI sequencer plugin that generates and combines sequences of notes or MIDI CC messages. | Misc | JUCE |
| [Overdraw](https://github.com/unevens/Overdraw) | [Overdraw](https://www.unevens.net/overdraw.html) is an audio plug-in that implements a waveshaper in which the transfer function of each channel is an automatable spline. | Effect | JUCE |
| [OVNI ORBIT](https://ovniaudio.com/orbit) | A free, open-source binaural movement engine: place a sound around your head, orbit it or fly it past. Set angle and distance on a radar, tempo-sync the orbit, add chaos and room, and the fly-by bends the pitch with real Doppler that emerges from propagation delay, not a pitch-shifter. IN PHASE keeps it mono-safe. VST3 + AU on macOS (universal), VST3 on Windows. AGPL-3.0, source at https://github.com/ovniaudio/orbita | Effect | JUCE |
| [OVNI SUPERNOVA](https://ovniaudio.com/supernova) | A free, open-source audio-reactive visual synth: drop in an image or a video and 262,144 GPU particles deform it with your sound. 50 worlds, MIDI triggers, four LFOs, Syphon output and MP4 export with the audio in sync. As a plugin the audio passes through bit-exact; the standalone app listens to your whole Mac. VST3 + AU + standalone app, macOS 11+ only (universal). AGPL-3.0, source at https://github.com/ovniaudio/ovni | Effect | JUCE |
| [OVNI TELESCOPE](https://ovniaudio.com/telescope) | A free, open-source audio analyser that measures your mix and writes down what it found: thirteen lenses over one engine, covering loudness to ITU-R BS.1770 with true peak, dynamics, spectrum, stereo and tonal balance. The thirteenth lens, VERDICT, runs 21 deterministic rules and writes each finding with the number and the rule that produced it. 0 samples of latency, bit-exact pass-through. VST3 + AU on macOS 11+ (universal). AGPL-3.0, source at https://github.com/ovniaudio/ovni | Effect | JUCE |
| [OwlBass](https://github.com/PentagramPro/OwlBass) | Additive bass synth | Instrument | JUCE |
| [Oxe FM Synth](https://github.com/oxesoft/oxefmsynth) | Multitimbral 8-operator FM synth (VST 2.4; Windows, Linux, macOS) | Instrument | VSTGUI |
| [Pakku](https://danielalves96.github.io/pakku-vst/) | Free and open-source multiband transient shaper with three-band or full-range processing for macOS and Windows | Effect | JUCE |
| [Panacea](https://github.com/consint/Panacea) | NOTE : i think there should be new framework added, since this is using [Cabbage](https://cabbageaudio.com/) , so for now i pick "No Framework" as option | Effect | N/A |
| [PeakEater](https://github.com/vvvar/PeakEater) | PeakEater is a free, easy-to-use wave-shaping plugin. PeakEater lets you choose between different [wave-shaping](https://en.wikipedia.org/wiki/Waveshaper) [functions](https://en.wikipedia.org/wiki/Sigmoid_function) to clip everything above ceiling level. Therefore, you can boost the overall volume of your track safely without worrying that some nasty peak would go above the maximum allowed volume level of your DAW. | Effect | JUCE |
| [PerceptoMap](https://github.com/hqrrr/PerceptoMap) | PerceptoMap is an open-source audio plugin (VST3) that visualizes psychoacoustic features of audio signals in real time | Effect | JUCE |
| [Phlegetron](https://github.com/igorski/phlegetron) | An audio plugin that provides multiple distortion effects with simple parameter control. The distortion can operate on two independent channels, either split by a crossover frequency or by harmonic bins. Tweaking the controls should allow you to tune in to specific frequencies for creating either pleasing or disturbing harmonic distortion, depending on what takes your fancy. | Effect | JUCE |
| [PitchedDelay](https://github.com/lkjbdsp/lkjb-plugins/tree/master/PitchedDelay) | PitchedDelay is a delay that allows the pitching the delayed signal. This can be done within or outside the feedback loop. | Effect | JUCE |
| [Plasma](https://github.com/Dimethoxy/Plasma) | Plasma is a free & open-source distortion powerhouse for VST3 hosts. Originally designed for Hardstyle, Gabber, Hardcore, and anything that needs raw, aggressive energy, Plasma lets you twist and destroy your sound with 12 brutal distortion styles and filters with extreme resonance capabilities. | Effect | JUCE |
| [plugdata](https://github.com/plugdata-team/plugdata) | Plugin wrapper around Pure Data, letting it be used as a plugin in your DAW | Misc | JUCE |
| [pMix](https://github.com/olilarkin/pMix2) | pMix (short for preset mixer) is a sound design, composition and performance tool that facilitates the control of multiple parameters using an intuitive graphical interface | Misc | JUCE |
| [PodcastPlugins](https://github.com/trummerschlunk/PodcastPlugins) | Podcast Plugins are easy-to-use plugins for speech enhancement, specifically designed for podcasters who can't or don't want to dig deeper into the craft of sound engineering. | Effect | DPF, Faust |
| [Pulp Fiction](https://github.com/CoconutAudio) | Multi-effects rack plugin | Effect | JUCE |
| [PulseDelay](https://github.com/teragonaudio/PulseDelay) | Timed delay effect | Effect | N/A |
| [Pult-EQ](https://github.com/consint/Pult-EQ) | Pult EQ is a free and open source Pultec style tube EQ VST3 plugin (64bit) for Linux and Windows. Pult EQ is not made for fine detailed work, but for adding mojo and sound coloration. You can boost the lows, the highs and the mids. You can saturate your sound or, of course, do the “Pultec trick”. The EQ features stereo and mid/side processing and the saturation comes with automatic gain compensation and up to 16 times oversampling. | Effect | Faust |
| [QDelay](https://github.com/tiagolr/qdelay) | QDelay (short for quick-delay) is a dual-delay with more features than it should for a free plugin that's supposed to be quick. While it offers nothing groundbreaking it is based on popular units like ReplikaXT and EchoBoy. The main goal is to create a free and open plug-in for my own productions, an alternative to the popular [Deelay](https://sixthsample.com/deelay/) by SixthSample without premium versions or trimmed features or on-line activation. | Effect | JUCE |
| [QtVST](https://github.com/mbrucher/QtVST) | VST plugins with a Qt interface | Effect | Qt |
| [Quad Morph Filter](https://github.com/OTODESK4193/QuadMorphFilter) | Quad Morph Filter is a high-performance, open-source VST3 plugin featuring 28 meticulously modeled filter algorithms that can be morphed together in real-time using an intuitive XY pad interface | Effect | JUCE |
| [quantumVerb](https://github.com/QVbDev/quantumVerb) | Convolution reverb plugin developed for [Quantum Music](http://www.quantum-music.ca/) (and the rest of the world) by 4th-year engineering students at [Polytechnique Montréal](http://www.polymtl.ca/en). | Effect | JUCE |
| [Quetzalcoatl](https://github.com/publicsamples/Quetzalcoatl/) | Quetzalcoatl is an 8 layer sample playback plugin | Instrument | N/A |
| [Ratatouille](https://github.com/brummer10/Ratatouille.lv2) | Ratatouille is a Neural Model loader and mixer | Effect | N/A |
| [RCSiner](https://github.com/RCJacH/RCSiner) | RCSiner is an audio plugin that employs phase-distortion and waveshaping techniques utilizing the sine function. It provides a collection of selectable formulas, each equipped with three adjustable parameters and the capability to transform through multiple processing stages. This versatile tool offers and extensive range of sonic possibilities, from subtle harmonic saturation to full-on destruction of the audio signal. | Effect | iPlug2 |
| [RdPiano](https://github.com/giulioz/rdpiano) | RdPiano accurately emulates SA-synthesis digital pianos, such as the Roland MKS-20, RD1000 and the Rhodes MK-80 electric piano. It simulates the CPU-B board reused in different models, emulating the CPU and the custom chips. The emulation of the custom chips is derived from silicon analysis. It also approximates the BBD chorus and tremolo effect, albeit less accurately than the digital emulation. | Instrument | JUCE |
| [RE201models](https://github.com/je3928/RE201models/tree/main) | This repository is dedicated to digital modelling of the Roland RE-201. | Effect | JUCE |
| [REACH](https://github.com/Sinuslabs/Reach) | Extraterrestrial Reverb for Electronic Music | Effect | JUCE |
| [Real-time Noise Suppression Plugin](https://github.com/werman/noise-suppression-for-voice) | A real-time noise suppression plugin for voice based on [Xiph's RNNoise](https://github.com/xiph/rnnoise). [More info about the base library](https://people.xiph.org/~jm/demo/rnnoise/). | Effect | JUCE |
| [Rechoir](https://github.com/igorski/rechoir) | Rechoir is a delay plug-in in which the echoes are pitch shifted to create a tempo synchronized harmony from the input signal. | Effect | VSTGUI |
| [REEV-R](https://github.com/tiagolr/reevr) | REEV-R is a cross-platform convolution reverb with modulation for pre/send and post/volume signals. | Effect | JUCE |
| [ReFine](https://github.com/lkjbdsp/lkjb-plugins/tree/master/ReFine) | ReFine is a plugin that allows to add a final polishing to your tracks, busses and masters. It extracts psycho-acoustic parameters from the source and thus allows to add warmth, space and punch to your mixes. This is done level dependent and rather subtle; you probably won't be able to create heavy distortion effects with this plugin. | Effect | JUCE |
| [Regrader](https://github.com/igorski/regrader) | Degenerative delay | Effect | VSTGUI |
| [Resonarium](https://github.com/gabrielsoule/resonarium) | Resonarium is a MPE-compatible physical modeling synthesizer, based on coupled string waveguide models. It is designed to encourage abstract sound design, exploration, and open-ended play. | Instrument | JUCE |
| [RetroPlug](https://github.com/tommitytom/RetroPlug) | A frontend for the SameBoy GameBoy emulator, with a focus on music creation | Instrument | iPlug2 |
| [RhyGa](https://github.com/odoare/RhyGa) | RhyGa is a simple yet versatile rhythmic gate effect for your DAW. It allows you to create tempo-synced patterns by modulating the volume of an incoming audio signal | Effect | JUCE |
| [Ripchord](https://github.com/trackbout/ripchord) | Ripchord is a free MIDI plugin for creating and remixing chord progressions. You can create custom chord presets from scratch, load expansion packs, or import any MIDI file that contains chords and Ripchord will automatically create a preset from it | Misc | JUCE |
| [RipplerX](https://github.com/tiagolr/ripplerx) | RipplerX is a physically modeled synth, capable of sounds similar to AAS Chromaphone and Ableton Collision. | Instrument | JUCE |
| [Roboverb](https://github.com/kushview/roboverb) | Roboverb is designed to produce a distinctive, "robotic" or metallic reverb sound, and its parameters are somewhat unique compared to typical reverb plugins. | Effect | JUCE |
| [Room Reverb](https://github.com/cvde/RoomReverb) | Room Reverb is a mono/stereo to stereo algorithmic reverb audio plugin with many presets. It uses the implementation of Moorer's early reflection model and Jon Dattorro's Progenitor Reverb from the Freeverb3 signal processing library. | Effect | JUCE |
| [Roth-AIR](https://github.com/danielrothmann/Roth-AIR) | Mixing tool for easily adding airy, crispy presence to audio | Effect | JUCE |
| [Rotor](https://github.com/blackboxaudio/rotor) | Rotor is a variable waveform ring modulation plugin targeting VST3 and AU for OS X and Windows platforms. It uses wavetable synthesis to generate various simple waveforms that act as the modulation signal for the input. It is compiled using the [JUCE](https://juce.com/) framework for C++. | Effect | JUCE |
| [RS Algorithmic Verb](https://github.com/reillypascal/RSAlgorithmicVerb) | Implements a number of different reverb algorithms, including plate and hall reverbs from Dattorro; Gardner's 1992 room reverbs; 4 feedback delay network reverbs using the "[FDN Toolbox](https://www.researchgate.net/publication/344467473_FDNTB_The_Feedback_Delay_Network_Toolbox)"; and two experimental/special-effect reverbs. | Effect | JUCE |
| [SAM-SPL 64](https://pongasoft.com/vst/SAM-SPL64.html) | [SAM-SPL 64](https://pongasoft.com/vst/SAM-SPL64.html) is an audio plugin which lets you easily split a sample in up to 64 slices | Instrument | N/A |
| [Schrammel OJD](https://github.com/JanosGit/Schrammel_OJD) | Model of a modern classic guitar distortion pedal | Effect | JUCE |
| [ScorchCrafter Guitar FX](https://sourceforge.net/projects/scorchcrafter/) | Audio DSP FX and plugins, mostly for guitar (amp sim) and other FX | Effect | VSTGUI |
| [Scream](https://github.com/Cure-Audio/Scream) | Scream is a versatile VST plugin that recreates the legendary Scream filter from Massive. Known for its aggressive, resonant tone and raw energy. | Effect | N/A |
| [SCVB (Synchain Vocal Balancer)](https://github.com/synchain-oss/scvb) | SCVB (Synchain Vocal Balancer) is a free, open-source (GPL-3.0-or-later) VST3 plugin built with JUCE. It analyses all the vocal tracks in a project together, works out pan and volume curves for each one and writes them into the DAW as ordinary automation that the user can edit. Tracks are cut into segments by phrase, every segment has its own editable and lockable pan and volume, and segments are joined with 20–300 ms ramps. | Effect | JUCE |
| [Setekh](https://github.com/fullfxmedia/setekh) | A minimalistic yet sonically powerful distortion plugin created and distributed via Full FX Media | Effect | JUCE |
| [sfizz](https://github.com/sfztools/sfizz) | SFZ parser library and instrument plugins | Instrument | VSTGUI |
| [ShoutVST](https://github.com/Iunusov/ShoutVST) | VST for streaming sound into Icecast/Shoutcast directly from VST hosts | Effect | VSTGUI, FLUID |
| [Signalizer](https://github.com/jthorborg/signalizer) | Real-time audio visualization plugin Signalizer | Effect | JUCE |
| [Simple Reverb](https://github.com/szkkng/simple-reverb) | Simple reverb plugin made with the JUCE DSP module | Effect | JUCE |
| [Sirial](https://github.com/tiagolr/sirial) | Sirial is a Rhythmic Delay where each tap can be placed and configured with different amplitudes and feedback giving total control on how the delay responds and the patterns it creates. | Effect | JUCE |
| [SmartGuitarAmp](https://github.com/GuitarML/SmartGuitarAmp) | Guitar amplifier-style plugin, that uses machine learning for emulating real world hardware | Instrument | JUCE |
| [SmartGuitarPedal](https://github.com/GuitarML/SmartGuitarPedal) | Guitar pedal-style plugin, that uses machine learning for emulating real world hardware | Effect | JUCE |
| [SMPLComp](https://github.com/p-hlp/SMPLComp) | A simple audio compressor plugin created with [JUCE](https://juce.com/) | Effect | JUCE |
| [Sound Analyser](https://github.com/adamstark/Sound-Analyser) | Real-time audio analysis to allow anyone to quickly set up and experiment with different algorithms | Effect | JUCE |
| [Sound of Music](https://github.com/CoconutAudio) | Multiband bitcrusher | Effect | JUCE |
| [Soundshed Guitar](https://guitar.soundshed.com) | Soundshed Guitar is a fully featured guitar/bass effects app and plugin with easy preset selection, extensive signal chain editing, Neural Amp Modelling (NAM A2 etc), Community presets, Jam backing jam tracks. | Effect | JUCE |
| [SoyBoy SP](https://github.com/t-sin/soyboy-sp.vst3) | SoyBoy SP is a VST3 instrument plugin to generate some GameBoy-like sounds. | Instrument | Rust VST |
| [Space Dust Synthesizer](https://github.com/gadalleore/Space_Dust_Synthesizer) | A pure CMake-based polyphonic synthesizer VST3 plugin built with JUCE 8. Cosmic particles of sound. | Instrument | JUCE |
| [SPARTA](https://github.com/leomccormack/SPARTA) | Spatial audio focused plug-in suite (Ambisonics encoders/decoders, 3-D panners/spatialisers, etc.) | Effect | SAF, JUCE |
| [Spectral Forge](https://github.com/Taikakim/spectral-forge) | A spectral, modular CLAP/VST3 multi-fx plugin for Linux/Windows/Mac. The plugin can do spectral dynamics and a number of other things in the frequency domain. | Effect | NIH-Plug |
| [SpectralAbyss Multiband-Saturation](https://github.com/pschaupp/spectral-abyss-multiband-saturation) | SpectralAbyss is a multiband saturation audio plugin built with [JUCE](https://juce.com/). It allows the distortion of three individual frequency bands using two different distortion algorithms. | Effect | JUCE |
| [Spice FX - Open Source Edition](https://github.com/DatanoiseTV/spice-oss) | A high-quality analog saturation VST3/AU/LV2 plugin with multiple distortion models. Open sourced in October 2025. | Effect | JUCE |
| [Spiro](https://github.com/p-o-l-e/spiro) | Semi-modular VST / Standalone Synthesizer | Instrument | JUCE |
| [Squeezer](https://github.com/mzuther/Squeezer) | Compressor with side-chain, several detection modes and filters, etc | Effect | JUCE |
| [SquelchBox](https://github.com/Hornfisk/squelchbox) | Emulation of Roland TB-303 Bass Line Synthesizer | Instrument | NIH-Plug |
| [Stem Extractor](https://github.com/dan-k-k/stem-extractor) | A real-time, AI-powered audio source separation plugin built with PyTorch, ONNX Runtime, and JUCE. This plugin dynamically isolates Vocals, Drums, Bass, and Other instruments from a full mix directly inside your DAW | Effect | JUCE |
| [Stereo Cross Delay](https://github.com/SpotlightKid/stereocrossdelay) | A stereo delay plugin with feedback and cross-mixing | Effect | DPF, Faust |
| [Stereo Gain](https://github.com/osam-cologne/stereogain) | A stereo gain plugin with parameter smoothing | Effect | DPF |
| [Stone Mistress](https://github.com/NaviCisco/StoneMistress) | Phase Shifter and Chorus audio plugin, inspired by Electro-Harmonix Stereo Electric Mistress and Small Stone pedals | Effect | JUCE |
| [string-machine](https://github.com/jpcima/string-machine) | This is a virtual-analog string ensemble synthesizer. | Instrument | DPF |
| [Super Destroy FX](https://github.com/sophiapoirier/destroyfx) | This is part of the [Destroy FX](http://destroyfx.org/) plugin pack. Destroy FX is a music software project of Sophia Poirier and Tom Murphy 7. Mostly audio effect plugins that destroy your sound. | Effect | VSTGUI |
| [SuperSpread](https://github.com/lkjbdsp/lkjb-plugins/tree/master/SuperSpread) | SuperSpread uses multiple pitch shifters to spread a signal thus allowing supersawing any input it is given. | Effect | JUCE |
| [Surge](https://surge-synthesizer.github.io/) | Subtractive wavetable synth | Instrument | VSTGUI |
| [Synister](https://github.com/the-synister/the-source) | Subtractive synth | Instrument | JUCE |
| [Syntage](https://github.com/lis355/Syntage) | VST 2.4 .Net Study Synth | Instrument | N/A |
| [TeAr](https://github.com/odoare/TeAr) | TeAr is an advanced polyrhythmic and polyphonic MIDI arpeggiator plugin. It features four independent arpeggiator engines, each with its own pattern, subdivision, and MIDI output channel. This allows for the creation of complex, evolving musical phrases and textures. | Effect | JUCE |
| [Temper](https://github.com/creativeintent/temper) | Digital distortion targeting VST, VST3, and AU for OS X and Windows | Effect | Faust, JUCE |
| [Terminal Velocity](https://github.com/ReplicatAudio/TerminalVelocity) | Simple MIDI velocity tool written in C++/JUCE. | Misc | JUCE |
| [Terrain](https://github.com/aaronaanderson/Terrain) | Terrain is a Wave Terrain Synthesis instrument. In wave terrain synthesis, a sound is produced via a 2D trajectory scanning over a 3D surface, or terrain. The timbre produced is dependent on the shape and parameters of the trajectory, as well as the shape of the scanned terrain. | Instrument | JUCE |
| [TestTone](https://github.com/Jun-Murakami/TestTone) | A minimal test-signal generator built on the same JUCE + WebView (Vite / React 19 / MUI 7) stack as the sibling plugins (ZeroComp / ZeroLimit / ZeroEQ). | Effect | JUCE |
| [The Analog Molecule](https://forum.cockos.com/showthread.php?t=305604) | JSFX Based frame plugin for Reaper. | Effect | DPF |
| [The Kiss of Shame](https://github.com/hollance/TheKissOfShame) | The Kiss of Shame – Tape Desecration Processor, debuted at the Audio Engineering Society Convention 2014 in Los Angeles, was a pioneering DAW plugin that leveraged commercial UX/UI design principles to shape its magnetic tape + circuitry emulation algorithms. | Effect | JUCE |
| [TIME-12](https://github.com/tiagolr/time12) | TIME-12 is a cross-platform is a delay modulator inspired by plugins like GrossBeat and ShaperBox. It can be used for a wide range of effects like stuttering, tape stop, glitch, scratch, reverse, pitch shift and more. It is the second version of [TIME-1](https://github.com/tiagolr/time1) rebuilt from scratch using the JUCE framework. | Effect | JUCE |
| [TinyVU](https://github.com/Jun-Murakami/TinyVU) | A minimalist VU meter plugin built with the same JUCE + WebView (Vite / React / MUI) stack as the sister plugins (ZeroComp / ZeroLimit / ZeroEQ / TestTone). | Effect | JUCE |
| [Tract Plugin Pack](https://github.com/xxx/tract-plugin-pack) | A collection of audio effect plugins (VST3, CLAP, standalone) built with [nih-plug](https://github.com/robbert-vdh/nih-plug) in Rust. | Effect | NIH-Plug |
| [traKmeter](https://github.com/mzuther/traKmeter) | Loudness meter for correctly setting up tracking and mixing levels | Effect | JUCE |
| [Transfer](https://github.com/MeijisIrlnd/Transfer) | Transfer is a waveshaper based distortion, except the transfer function is JIT compiled from text inputted by the user. Starting as a tool for testing different transfer functions in other projects, it has evolved into a pretty cool and unique plugin (disclaimer it might not be that unique I have done absolutely no market research whatsoever). It also has a built in gate, and an emphasis filter, which applies the filters to the signal pre waveshaping, then applies the exact opposite filter post waveshaping. Due to popular demand (by popular I mean that one guy on reddit), it now also has has 16x oversampling and you can't turn it off sorry I don't make the rules. | Effect | JUCE |
| [TRANSFORMANT](https://github.com/igorski/transformant) | Transformant is a VST/AU plug-in which provides a stereo formant filter effect, driven by oscillators and obliterated to gravel through bit crushing or wave shaping. | Effect | JUCE |
| [Tumult](https://github.com/consint/Tumult) | Tumult makes noise. Tumult texturizes, accentuates and adds warmth and age. Tumult comes with 100 hand-picked noises. You can choose one of them or import your own samples and play them raw, let them follow your sounds or duck them away. Tumult comes with an 5-band EQ that lets you shape the noises to your liking. Tumult is a free and open source 64bit VST3 effect plugin for Linux and Windows. | Effect | JUCE |
| [Tunefish](https://github.com/paynebc/tunefish) | VST virtual analog synthesizer | Instrument | JUCE |
| [Uhhyou Plugins](https://ryukau.github.io/VSTPlugins/index.html) | Uhhyou Plugins Collection | Effect | N/A |
| [Ultramaster KR-106](https://github.com/kayrockscreenprinting/ultramaster_kr106) | A synthesizer plugin emulating the Roland Juno-6, Juno-60, and Juno-106 | Instrument | JUCE |
| [VAC-6V Volume Analyzer & Controller](https://codeberg.org/pongasoft/vst-vac-6v) | NOTE : i put no framework, and i think could be added [Jamba](https://codeberg.org/pongasoft/jamba) as new framework option in drop down | Effect | N/A |
| [Valentine](https://github.com/tote-bag-labs/valentine) | Valentine is a compressor and distortion processor. It was inspired by the hyper compressed and crushed textures in the seminal Justice record, †. Using it is easy: turning input up makes the signal louder, more compressed, and more saturated. Turning crush up adds digital distortion. | Effect | JUCE |
| [Vaporizer2](https://github.com/VASTDynamics/Vaporizer2) | Hybrid wavetable additive / subtractive VST / AU / AAX synthesizer / sampler workstation plugin | Instrument | JUCE |
| [VCV Rack](https://github.com/VCVRack/Rack) | Virtual modular synth | Misc | RtAudio |
| [Vibrato Plugin](https://github.com/Speechrezz/VibratoPlugin) | An effects plugin which adds vibrato to the incoming signal. | Effect | JUCE |
| [VinSynth](https://github.com/ashaydave/VinSynth) | VinSynth is a monophonic synthesizer with MIDI input, an interpolated delay effect, a lo-fi style bit crusher with a speed control that affects how fast the bit crushing happens, and a low/high pass filter | Instrument | JUCE |
| [VisiMusic](https://github.com/darilin98/visimusic) | Effect plugin that applies audio modulation, configured based on a live video input. This creates unique soundscapes connected to visual content. | Effect | N/A |
| [Vital](https://github.com/mtytel/vital) | Spectral warping wavetable synthesizer | Instrument | JUCE |
| [vitOTTx](https://github.com/Sakhnovkrg/vitOTTx) | Multiband compressor from famous spectral warping synthesizer. | Effect | JUCE |
| [Vocal Gate](https://github.com/dan-k-k/vocal-gate) | Free real-time AI Noise Gate VST3/AU plugin. Removes coughs, sneezes, and other artifacts from your live streams, podcasts, and videos. | Effect | JUCE |
| [VST2413](https://github.com/keijiro/vst2413) | FM synth based on emulator of YM2413 (OPLL) chip used in Sega Master System and FM-PAC MSX expansion | Instrument | N/A |
| [VstProfiler](https://github.com/QuentinStoll/VstProfiler) | We are working on an open source JUCE vst3 plug-in that capture guitar amplifier and cabinet and emulate them in real time for guitarists. | Effect | JUCE |
| [VSTSID](https://github.com/igorski/VSTSID) | SID synthesizer instrument | Instrument | N/A |
| [WarpCore](https://github.com/ManasWolrd/WarpCore) | WarpCore is a multi-band spectrum inversion plugin, similar to the time-domain local spectrum inversion effect of PiWarp/Wormhole. | Effect | JUCE |
| [Wavetable](https://github.com/FigBug/Wavetable) | A 2 oscillator wavetable synth with flexible modulation options | Instrument | JUCE |
| [WebCZ101](https://github.com/webaudiomodules/webcz101) | Virtual CZ101 synth in a browser | Instrument | WAM |
| [WebDX7](https://github.com/webaudiomodules/webdx7) | Virtual Yamaha DX7 synth in a browser | Instrument | WAM |
| [Wolf Shaper](https://github.com/pdesaulniers/wolf-shaper) | Waveshaper plugin with spline-based graph editor | Effect | DPF |
| [WSTD DL3Y](https://github.com/Wasted-Audio/wstd-dl3y) | Multiband [delay](https://wasted.audio/software/wstd_dl3y) plugin. | Effect | DPF |
| [WSTD FLANGR](https://github.com/Wasted-Audio/wstd-flangr) | Simple stereo [Flanger](https://wasted.audio/software/wstd_flangr) plugin. | Effect | DPF |
| [WX CRUSHER](https://github.com/wxxminjeong/WX_CRUSHER) | WX CRUSHER is a high-gain, digital distortion engine engineered for Rage, Digicore, and Dark Trap production, abandoning analog warmth for digital coldness. | Effect | JUCE |
| [XenRoll](https://github.com/Ankalot/XenRoll) | Unique microtonal piano roll audio plugin | Misc | JUCE |
| [Xolotl](https://github.com/publicsamples/Xolotl) | Xolotl is an open source "harmonic" synthesiser built with [HISE](https://github.com/christophhart/HISE) | Instrument | N/A |
| [YK Chorus](https://github.com/SpotlightKid/ykchorus) | Chorus audio effect plugin based on DSP code by TAL | Effect | DPF |
| [zam-plugins](https://github.com/zamaudio/zam-plugins) | LADSPA/LV2/VST/JACK audio plugins for high-quality processing | Effect | DPF |
| [ZeroComp](https://github.com/Jun-Murakami/ZeroComp) | A zero-latency feedforward compressor for broadcast, streaming, and live production, with four analog-flavored modes (VCA / Opto / FET / Vari-Mu). | Effect | JUCE |
| [ZeroEQ](https://github.com/Jun-Murakami/ZeroEQ) | A zero-latency, spectrum-analyzer-integrated parametric equalizer for broadcast, streaming, live, and mastering work. 11 fixed-slot bands of minimum-phase IIR (2× HPF + Low Shelf + 6× Bell + High Shelf + LPF), with per-band drag, overlaid on a Pre / Post FFT analyzer | Effect | JUCE |
| [ZeroLimit](https://github.com/Jun-Murakami/ZeroLimit) | A zero-latency brickwall limiter for broadcast, streaming, and music mastering | Effect | JUCE |
| [Zippify](https://github.com/GrieferPig/zippify) | lil' simple distortion/clipper | Effect | Rust VST |
| [zmann](https://github.com/zmann-org/zmann) | Collection of instruments designed to elevate your audio production experience. | Instrument | NIH-Plug |
| [zynaddsubfx](https://github.com/zynaddsubfx/zynaddsubfx) | Additive/Subtractive AM/FM synthesizer with effects | Instrument | FLTK |

Collections
-----------

* [Audio Plugin Soko-kun](https://audio-soko-kun.allegromoltov.jp/about?lang=en) — unofficial catalog of open-source audio plugins (VST 3, CLAP, LV2, AU) with checked GitHub release files and an MCP server
* [Awesome JUCE](https://github.com/sudara/awesome-juce) — list of JUCE libraries, plugins and utilities
* [Hybrid Multimedia Production Suite](https://github.com/forart/HyMPS) — Collection of open software for a platform-independent advanced audio/video contents production suite
* [Linux DAW](https://linuxdaw.org/) — list of audio software and plugins, many of which are open-source
* [Linux Synths](https://linuxsynths.com/) — list of linux based synths, many of which are open-source
* [Mach1 Spatial System](https://github.com/mach1studios/m1-spatialsystem) — foundational plugins for spatial and multichannel audio mixing focused around vector panning
* [Open Audio Stack](https://github.com/open-audio-stack) — audio plugin management software, registry of StudioRack, OwlPlug, etc.
* [OpenAV](https://openavproductions.com/) — collection of instruments, effects, and development tool kits for Linux.
* [SFZ Instruments](https://sfzinstruments.github.io/) — list of SFZ instruments, most of which are free
* [StudioRack](https://studiorack.github.io/studiorack-site/) — open-source audio plugin registry, app and command line tools
* [VCV library](https://github.com/VCVRack/library) — library of plugins compatible with VCV Plugin Manager

Audio Apps
----------

| Software | Source | Description |
| --- | --- | --- |
| [4Track](https://www.4track.cc) | [https://github.com/andreboekhorst//4-track-recorder](https://github.com/https://github.com/andreboekhorst//4-track-recorder) | 4track.cc is a web-based reimagining of a classic 4-track tape recorder, built with Svelte 5. Users can record, mix, and play back audio across four independent tracks, like the physical cassette recorders used by home musicians. Finished recordings ("cassettes") can be saved locally or shared with others via a link. |
| [ADSR](https://adsr.vercel.app/) | [satelllte/adsr](https://github.com/satelllte/adsr) | Simple web-based ADSR synth |
| [Ardour](https://ardour.org/) | [Ardour/ardour](https://github.com/Ardour/ardour) | DAW |
| ASIO2WASAPI | [levmin/ASIO2WASAPI](https://github.com/levmin/ASIO2WASAPI) | Universal ASIO driver for Windows |
| [Audacity](https://www.audacityteam.org/) | [audacity/audacity](https://github.com/audacity/audacity) | Audio editor |
| [AudioKit Synth One](https://audiokitpro.com/synth/) | [AudioKit/AudioKitSynthOne](https://github.com/AudioKit/AudioKitSynthOne) | Open-Source iOS Synthesizer App |
| [AudioLens for VS Code](https://marketplace.visualstudio.com/items?itemName=simzhou.audiolens) | [SimZhou/vscode-audiolens](https://github.com/SimZhou/vscode-audiolens) | VS Code extension for audio playback, per-channel waveforms and spectrograms, selection analysis, and WAV export. |
| [Bosca Ceoil](https://boscaceoil.net/) | [TerryCavanagh/boscaceoil](https://github.com/TerryCavanagh/boscaceoil) | Fun stand-alone beginner synthesiser |
| [butterDAWg](https://github.com/Jaybee18/butterDAWg) | [Jaybee18/butterDAWg](https://github.com/Jaybee18/butterDAWg) | DAW (WIP) |
| [Carla](https://kx.studio/Applications:Carla) | [falkTX/Carla](https://github.com/falkTX/Carla) | GNU/Linux Plugin Host |
| [ChucK](https://chuck.stanford.edu/) | [ccrma/chuck](https://github.com/ccrma/chuck) | Strongly-timed, Concurrent, and On-the-fly Music Programming Language |
| [Coincident Spectra](https://github.com/bgins/coincident-spectra) | [bgins/coincident-spectra](https://github.com/bgins/coincident-spectra) | A spectral-microtuning additive synthesizer |
| [ComposeYogi](https://composeyogi.com) | [AppsYogi-com/ComposeYogi](https://github.com/AppsYogi-com/ComposeYogi) | The open-source Ableton-style music composer for the web |
| [ConcertCutter](https://lmontalbano.github.io/ConcertCutterWebSite/) | [LMontalbano/ConcertCutter](https://github.com/LMontalbano/ConcertCutter) | ConcertCutter is an MIT-licensed standalone Windows app for splitting a continuous live WAV recording into songs. It suggests cut points that users can review and adjust before exporting tracks. Audio is processed locally. The current portable executable is unsigned. |
| [ConvertWithMoss](https://www.mossgrabers.de/Software/ConvertWithMoss/ConvertWithMoss.html) | [git-moss/ConvertWithMoss](https://github.com/git-moss/ConvertWithMoss) | Converts multisamples from a source format (WAV, multisample, KMP, wavestate, NKI, SFZ, SoundFont 2) to a different destination format. |
| [Device](https://devicedaw.github.io/) | [devicedaw/device](https://github.com/devicedaw/device) | Free, open-source DAW for macOS, Windows and Linux. Record audio, piano roll, mixer and automation, hosts AU, VST3 and CLAP plugins, 44 built-in instruments and effects, and AI apps that support MCP can read and edit the open project. Pre-alpha. |
| [DJAP (DJ Audio Processor)](https://hhaken.nl/djap/) | [hghaken/DJAP](https://github.com/hghaken/DJAP) | Free, open-source Windows application for DJs that keeps every track at a consistent target loudness (LUFS / EBU R 128): two independent stereo decks (ASIO / WASAPI / DirectSound / MME) with leveller, compressor, multiband and true-peak limiter, EQ and analysis meters. Also ships as a VST3 plugin. GPL-3.0. |
| [Drum Beat Repo](https://github.com/babali42/drumbeatrepo) | [babali42/drumbeatrepo](https://github.com/babali42/drumbeatrepo) | An interactive library of drums patterns |
| [Easy Effects](https://wwmm.github.io/easyeffects/) | [wwmm/easyeffects](https://github.com/wwmm/easyeffects) | Limiter, compressor, convolver, equalizer and auto volume and many other plugins for PipeWire applications |
| [Element](https://kushview.net/element/) | [Kushview/Element](https://github.com/Kushview/Element) | Advanced Audio Plugin Host |
| [Elementary Grid](https://teetow.com/elementary_grid/) | [teetow/elementary_grid](https://github.com/teetow/elementary_grid) | A tonegrid synth made with Elementary Audio and React |
| EmuSC | [skjelten/emusc](https://github.com/skjelten/emusc) | EmuSC is a software synthesizer that aims to emulate the Roland Sound Canvas SC-55 lineup to recreate the original sounds of these '90s era synthesizers. Emulation is done by extracting relevant information from the original control and PCM ROMs and reimplement the synth's behavior in modern C+ |
| [FFAB](https://www.disuye.com/ffab) | [disuye/FFAB](https://github.com/disuye/FFAB) | FFAB is a cross-platform, complex audio batch processor, drag & drop effects rack, command builder & graphical user interface for FFmpeg. Audio only, but with video passthrough. Easily create filter chains, save presets, run or export FFmpeg commands, multi-input/-output batching algorithms, divide jobs across parallel FFmpeg instances... with full logs to file. It does everything FFmpeg does, but in a less cryptic manner. |
| FlexASIO | [dechamps/FlexASIO](https://github.com/dechamps/FlexASIO) | Universal ASIO driver for Windows |
| [Furnace](https://github.com/tildearrow/furnace) | [tildearrow/furnace](https://github.com/tildearrow/furnace) | Tracker sequencer with a huge selection of game system chips |
| [Giada](https://www.giadamusic.com/) | [monocasual/giada](https://github.com/monocasual/giada) | Loop machine |
| [Guitarix](https://guitarix.org/) | [SourceForge → guitarix](https://sourceforge.net/projects/guitarix) | GNU/Linux Virtual Amplifier |
| [Harmonoid](https://github.com/harmonoid/harmonoid) | [harmonoid/harmonoid](https://github.com/harmonoid/harmonoid) | Cross-platform music player (Mobile & Desktop) written in Flutter |
| [Helio Workstation](https://helio.fm/) | [helio-fm/helio-workstation](https://github.com/helio-fm/helio-workstation) | Sequencer |
| [HISE](http://hise.audio/) | [christophhart/HISE](https://github.com/christophhart/HISE) | Cross-platform framework/application for building sample-based virtual instruments (VST, AU, AAX) |
| [Hydrogen](http://hydrogen-music.org/) | [hydrogen-music/hydrogen](https://github.com/hydrogen-music/hydrogen) | Drum machine |
| [JSS-01](https://javascript-software-synthesizer.vercel.app/) | [michaelkolesidis/javascript-software-synthesizer](https://github.com/michaelkolesidis/javascript-software-synthesizer) | JavaScript Software Synthesizer |
| Kholors | [QuentinFAIDIDE/Kholors](https://github.com/QuentinFAIDIDE/Kholors) | A digital audio workstation without tracks and where you edit samples in the frequency domains directly. See [this demo](https://www.youtube.com/watch?v=TeF4ExiSIbU). |
| [LibreTracks](https://libretracks.com/) | [otonielpv/LibreTracks](https://github.com/otonielpv/LibreTracks) | Free, open-source multitrack playback app for live performance (backing tracks, click and voice guide). Build setlists, jump between song sections, warp tempo and pitch, route stems to multiple outputs, send MIDI, and control it remotely from a phone or tablet. Runs on Windows, macOS, Linux, Android and iOS. Built with Tauri, Rust and a C++ audio engine. |
| [LMMS](https://lmms.io/) | [LMMS/lmms](https://github.com/LMMS/lmms) | DAW |
| [Matchering 2.0](https://pypi.org/project/matchering/) | [sergree/matchering](https://github.com/sergree/matchering) | Open-source web application for automatic reference-based audio mastering. |
| [Mididash](https://tiagolr.github.io/mididash/) | [tiagolr/mididash](https://github.com/tiagolr/mididash) | Mididash is an open source MIDI routing software with a node-based interface and Lua scripting. A modern take on programs like [MIDI-OX](http://www.midiox.com/). |
| [motu-ui](https://dvinerlove.github.io/motu-ui/) | [dvinerlove/motu-ui](https://github.com/dvinerlove/motu-ui) | Free, open-source Windows control panel for MOTU M-series (M2/M4/M6) USB audio interfaces. Adds what the stock panel lacks: live input/output/loopback level meters (including the loopback signal that OBS and recorders receive), a test-tone button, buffer-size and sample-rate control, low-latency mode, WaveSRC toggle, editable presets, and a driver update check. Built with WinUI 3 / .NET on top of the official MOTU driver. |
| [Musescore](https://musescore.org/en) | [musescore/Musescore](https://github.com/musescore/Musescore) | A notation and sheet music app |
| [Musical garden](https://musicalgarden.eliasjarzombek.com/) | [ejarzo/musical-garden](https://github.com/ejarzo/musical-garden) | A web instrument that allows you to make music by tending to a virtual garden |
| [NewMixer](https://github.com/jatinchowdhury18/NewMixer) | [jatinchowdhury18/NewMixer](https://github.com/jatinchowdhury18/NewMixer) | Mixing Software |
| [Nota](https://github.com/nota-daw/nota) | [nota-daw/Nota](https://github.com/nota-daw/Nota) | Nota is a cross-platform digital audio workstation (DAW) written in C++/C#/Avalonia/JUCE |
| OpenDaw | [glenwrhodes/OpenDaw](https://github.com/glenwrhodes/OpenDaw) | A free, open-source Digital Audio Workstation for Windows, macOS, and Linux |
| [OpenMPT](https://openmpt.org/) | [OpenMPT/openmpt](https://github.com/OpenMPT/openmpt) | Popular tracker (formerly ModPlug Tracker) for Windows with support for IT, XM, S3M, MOD modules, VST plugins and ASIO |
| [OpenUtau](https://www.openutau.com/) | [stakira/OpenUtau](https://github.com/stakira/OpenUtau) | Singing synthesis platform for Windows, Mac and Linux that support UTAU voicebanks and machine learning voicebanks. |
| [OpenX32](https://discourse.openmixerproject.de/) | [OpenMixerProject/OpenX32](https://github.com/OpenMixerProject/OpenX32) | Linux and Custom Firmware for the Behringer X32 Audio-Mixing-Console. |
| [orDrumbox](https://www.ordrumbox.com/) | [SourceForge → ordrumbox](https://sourceforge.net/projects/ordrumbox) | Drum machine |
| [ossia score](https://ossia.io) | [ossia/score](https://github.com/ossia/score) | Cross-platform intermedia sequencer |
| [OwlPlug](https://owlplug.com/) | [DropSnorz/OwlPlug](https://github.com/DropSnorz/OwlPlug) | Audio plugin manager |
| [Patchcab](https://github.com/spectrome/patchcab) | [spectrome/patchcab](https://github.com/spectrome/patchcab) | Modular Eurorack style synthesizer made with Web Audio |
| [Psycle](http://psycle.pastnotecut.org/portal.php) | [SourceForge → psycle](https://sourceforge.net/projects/psycle) | Modular music tracker |
| [PulseQuaver](https://valent-in.github.io/pulseq) | [Valent-in/pulseq](https://github.com/Valent-in/pulseq) | Minimalistic web-application for creating electronic music with digital synthesizers. Initially designed as sketching tool but can be used for making full-fledged tracks |
| [ReBuzz Digital Audio Workstation](https://github.com/wasteddesign/ReBuzz) | [/ReBuzz](https://github.com//ReBuzz) | ReBuzz is a modular digital audio workstation (DAW) built upon the foundation of [Jeskola Buzz](https://jeskola.net/buzz/) software. Written in C |
| [SampleScanner](https://github.com/psobot/SampleScanner) | [psobot/SampleScanner](https://github.com/psobot/SampleScanner) | Tool for auto-sampling hardware instruments |
| [SFZ to HISE converter](https://keypleezer.com/sfz-to-hise-converter/) | [anderseklov/SFZ-to-HISE-converter](https://github.com/anderseklov/SFZ-to-HISE-converter) | JavaScript app that translates SFZ instrument files into HISE samplemaps and JSON data objects. Runs in a modern web browser. MIT license. |
| [Shape Your Music](https://shapeyourmusic.dev/) | [ejarzo/Shape-Your-Music](https://github.com/ejarzo/Shape-Your-Music) | A web application for drawing music |
| [Sonic Pi](https://sonic-pi.net/) | [sonic-pi-net/sonic-pi](https://github.com/sonic-pi-net/sonic-pi) | Code-based music creation and performance tool |
| [SonoBus](https://sonobus.net/) | [sonosaurus/sonobus](https://github.com/sonosaurus/sonobus) | SonoBus is an easy to use application for streaming high-quality, low-latency peer-to-peer audio between devices over the internet or a local network. |
| [Soundshed](https://soundshed.com) | [soundshed/soundshed-app](https://github.com/soundshed/soundshed-app) | Browse and manage favourite tones, control your smart amp/fx (Spark Amp etc), jam to video backing tracks, learn chords and scales. |
| [SpectMorph](https://www.spectmorph.org/) | [swesterfeld/spectmorph](https://github.com/swesterfeld/spectmorph) | SpectMorph is a free software project which allows to analyze samples of musical instruments, and to combine them (morphing). It can be used to construct hybrid sounds, for instance a sound between a trumpet and a flute; or smooth transitions, for instance a sound that starts as a trumpet and then gradually changes to a flute |
| Stargate DAW | [stargatedaw/stargate](https://github.com/stargatedaw/stargate) | Cross-platform, all-in-one DAW and plugin suite |
| Strauss | [Noahdw/Strauss](https://github.com/Noahdw/Strauss) | Strauss is a Digital Audio Workstation / Notation software that attempts to create a more efficient workflow for the modern composer |
| [StudioRack](https://studiorack.github.io/studiorack-site/) | [studiorack/studiorack-app](https://github.com/studiorack/studiorack-app) | Audio plugin manager |
| [SuperCollider](https://supercollider.github.io/) | [supercollider/supercollider](https://github.com/supercollider/supercollider) | SuperCollider is a platform for audio synthesis and algorithmic composition, used by musicians, artists, and researchers working with sound. |
| [Synkopa](https://miskibin.github.io/synkopa/) | [miskibin/synkopa](https://github.com/miskibin/synkopa) | Free, open-source DAW for Windows, Linux and macOS built with Rust. Features a pattern-based workflow, piano roll, mixer, audio recording, built-in instruments and effects, curated sounds and VST3 support. |
| [VCV Rack](https://vcvrack.com/) | [VCVRack/Rack](https://github.com/VCVRack/Rack) | Modular synth |
| VocalShaper | [Do-sth-sharp/VocalShaper](https://github.com/Do-sth-sharp/VocalShaper) | A JUCE-based Open Source DAW. This DAW is lightweight and can meet most daily usage needs. |
| yabridge | [robbert-vdh/yabridge](https://github.com/robbert-vdh/yabridge) | Linux bridge for Windows VSTs |
| [Zrythm](https://www.zrythm.org/) | [zrythm/zrythm](https://github.com/zrythm/zrythm) | DAW |

Software Development Libraries & APIs
------------------------------

| Library | Source | Description |
| --- | --- | --- |
| AAP | [atsushieno/aap-core](https://github.com/atsushieno/aap-core) | Plugin format for Android. Supports JUCE and LV2. |
| [AudioKit](https://www.audiokit.io/) | [AudioKit/AudioKit](https://github.com/AudioKit/AudioKit) | Swift audio synthesis, processing, & analysis platform for iOS, macOS and tvOS |
| [AudioPlugSharp](https://github.com/mikeoliphant/AudioPlugSharp/) | [mikeoliphant/AudioPlugSharp](https://github.com/mikeoliphant/AudioPlugSharp) | Easily create VST (VST3) audio plugins in C# .NET |
| [Avendish](https://celtera.github.io/avendish) | [celtera/avendish](https://github.com/celtera/avendish) | C++20 framework for any sort of audio / video / midi media objects |
| [Cabbage](https://cabbageaudio.com/) | [rorywalsh/cabbage](https://github.com/rorywalsh/cabbage) | Framework for developing audio plugins and standalone instruments with Csound |
| [Clap](https://github.com/free-audio/clap) | [free-audio/clap](https://github.com/free-audio/clap) | CLAP stands for CLever Audio Plugin. It is an audio plugin ABI which defines a standard for Digital Audio Workstations and audio plugins (synthesizers, audio effects, ...) to work together. |
| [Cmajor](https://cmajor.dev/) | [SoundStacks/cmajor](https://github.com/SoundStacks/cmajor) | Cmajor is a programming language for writing fast, portable audio software. |
| [Csound](https://csound.com/) | [csound/csound](https://github.com/csound/csound) | Programming language for sound and music synthesis |
| [DawDreamer](https://github.com/DBraun/DawDreamer) | [DBraun/DawDreamer](https://github.com/DBraun/DawDreamer) | Audio-processing Python framework supporting core DAW features written with JUCE |
| [DawVert](https://github.com/SatyrDiamond/DawVert) | [SatyrDiamond/DawVert](https://github.com/SatyrDiamond/DawVert) | DAW Project File Converter written in Python |
| [DPF](https://distrho.sourceforge.io/) | [DISTRHO/DPF](https://github.com/DISTRHO/DPF) | C++ framework for creating cross-platform audio plugins. DPF can build for LADSPA, DSSI, LV2, VST2, VST3, CLAP, and AU formats. |
| [Dplug](https://dplug.org/) | [AuburnSounds/Dplug](https://github.com/AuburnSounds/Dplug) | Dplug lets you create audio plug-ins with unmatched simplicity and speed, using the D language. |
| [Elementary](https://www.elementary.audio/) | [elemaudio/elementary](https://github.com/elemaudio/elementary) | JavaScript runtime for writing native audio applications, as well as a library and framework for composing audio signal processes. |
| [Faust](https://faust.grame.fr/) | [grame-cncm/faust](https://github.com/grame-cncm/faust) | Functional programming language for real-time signal processing |
| [FluidSynth](https://www.fluidsynth.org/) | [FluidSynth/fluidsynth](https://github.com/FluidSynth/fluidsynth) | Real-time synth based on the SoundFont 2 specifications |
| [Heavy](https://wasted-audio.github.io/hvcc/) | [Wasted-Audio/hvcc](https://github.com/Wasted-Audio/hvcc) | The heavy hvcc compiler for Pure Data patches. With generators for Daisy, DPF, FMOD, JS, OWL, PD External, Unity, and Wwise frameworks. |
| [iPlug 2](https://iplug2.github.io/) | [iPlug2/iPlug2](https://github.com/iPlug2/iPlug2) | Simple-to-use C++ framework for developing cross-platform audio plugins/apps |
| [JUCE](https://juce.com) | [juce-framework/JUCE](https://github.com/juce-framework/JUCE) | Cross-platform C++ framework for developing desktop and mobile apps and audio plugins |
| [jVSTwRapper](http://jvstwrapper.sourceforge.net/) | [SourceForge → jvstwrapper](https://sourceforge.net/projects/jvstwrapper) | Wrapper to write audio plugins in Java (VST 2.4, AU, LADSPA; Windows, Linux, macOS) |
| [libopenmpt](https://lib.openmpt.org/libopenmpt/) | [OpenMPT/openmpt](https://github.com/OpenMPT/openmpt) | Cross-platform C/C++ module-playback library based on OpenMPT |
| [libspatialaudio](https://videolabs.io) | [videolabs/libspatialaudio](https://github.com/videolabs/libspatialaudio) | Cross-platform C++ library for Ambisonic encoding and decoding, filtering and binaural rendering |
| Nallely | [dr-schlange/nallely-midi](https://github.com/dr-schlange/nallely-midi) | Python library meta-synth oriented for scripting your MIDI devices, create virtual modules (LFOs, Envelope Generator, graphical visuals, ...), map all of them together dynamically. Also provides a websocket-bus to create visuals/modules with other languages and a websocket-based protocol to control the core library at run time. |
| NIH-plug | [robbert-vdh/nih-plug](https://github.com/robbert-vdh/nih-plug) | Rust VST3 and CLAP plugin framework and plugins |
| [PortAudio](http://www.portaudio.com/) | [Assembla → portaudio](https://app.assembla.com/spaces/portaudio/git/source) | Cross-platform audio I/O library |
| [Qubx](https://github.com/PasqualeMainolfi/Qubx) | [PasqualeMainolfi/Qubx](https://github.com/PasqualeMainolfi/Qubx) | Rust library for queue-based multithreaded real-time parallel audio streams processing and management |
| [r-audio](https://github.com/bbc/r-audio) | [bbc/r-audio](https://github.com/bbc/r-audio) | A library of React components for building Web Audio graphs. |
| RtAudio | [thestk/rtaudio](https://github.com/thestk/rtaudio) | C++ classes for cross-platform real-time audio I/O |
| rust-vst | [rust-dsp/rust-vst](https://github.com/rust-dsp/rust-vst) | VST 2.4 API implementation in the Rust language |
| [RustAudio](https://rust.audio/) | [rustaudio/](https://github.com/rustaudio/) | Collection of audio processing and plugin libraries for the Rust language |
| [SAF](https://leomccormack.github.io/Spatial_Audio_Framework/) | [leomccormack/Spatial_Audio_Framework](https://github.com/leomccormack/Spatial_Audio_Framework) | Cross-platform framework for developing spatial audio related algorithms and software in C/C++ |
| [SOUL](https://soul.dev/) | [soul-lang/SOUL](https://github.com/soul-lang/SOUL) | SOUL (SOUnd Language) is an attempt to modernise and optimise the way high-performance, low-latency audio code is written and executed. |
| [Soundpipe](https://paulbatchelor.github.io/proj/soundpipe.html) | [PaulBatchelor/Soundpipe](https://github.com/PaulBatchelor/Soundpipe) | Lightweight music DSP library written in C; over 100 modules, many ported from Csound |
| [Tone.js](https://tonejs.github.io/) | [Tonejs/Tone.js](https://github.com/Tonejs/Tone.js) | A Web Audio framework for making interactive music in the browser. |
| [tracktion_engine](https://www.tracktion.com/develop/tracktion-engine) | [Tracktion/tracktion_engine](https://github.com/Tracktion/tracktion_engine) | Tracktion Engine module. You can build anything from a simple file-player or sequencer to a full blown DAW. |
| VSTGUI | [steinbergmedia/vstgui](https://github.com/steinbergmedia/vstgui) | User-interface toolkit mainly for audio plugins |
| WDL-OL | [olilarkin/wdl-ol](https://github.com/olilarkin/wdl-ol) | Simple-to-use C++ framework for developing cross-platform audio plugins (superseded by iPlug 2) |
| [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) | [WebAudio/web-audio-api](https://github.com/WebAudio/web-audio-api) | The Web Audio API provides a powerful and versatile system for controlling audio on the Web, allowing developers to choose audio sources, add effects to audio, create audio visualizations, apply spatial effects (such as panning) and much more. |
| [WebAudioModules](https://www.webaudiomodules.com) | [webaudiomodules/](https://github.com/webaudiomodules/) | WAM (WebAudioModules) — synthesizers and audio effects processors for web browsers |
| [WebCodecs Audio Visualizer Starter](https://audiovisualizeronline.com/) | [soler-yang/webcodecs-audio-visualizer-starter](https://github.com/soler-yang/webcodecs-audio-visualizer-starter) | MIT-licensed JavaScript Web Audio API and WebCodecs library for real-time audio spectrum analysis, Canvas/OffscreenCanvas visualization rendering, and client-side MP4/WebM export with AAC priming delay compensation. |
| [WEBMIDI.js](https://webmidijs.org/) | [djipco/webmidi](https://github.com/djipco/webmidi) | WEBMIDI.js makes it easy to interact with MIDI instruments directly from a web browser or from Node.js |

Code Samples
------------

* [FFTConvolver](https://github.com/HiFi-LoFi/FFTConvolver) — audio convolution algorithm in C++ for real-time audio processing
* [KlangFalter](https://github.com/HiFi-LoFi/KlangFalter) — convolution audio plugin (e.g. for usage as convolution reverb)
* [py-modular](https://py-modular.readthedocs.io/) — modular and experimental programming environment with basic DSP routines in Python

Open Data Resources
-------------------

* [Destiny Open Audio Mastering, DAW Shortcuts & Speech Verification Resources](https://nandai.org/tutorials) — Open-access 1080p60 workstation tutorials including 48 kHz ITU-R BS.1770-4 cinema audio mastering (https://nandai.org/tutorials), DAW NSMenu shortcut maps (https://nandai.org/shortcuts), Ed25519-signed Kokoro-82M TTS and Parakeet-TDT speech model metadata (https://nandai.org/models), and MIT Python verification tools (`karany97/destiny` at https://github.com/karany97/destiny and live 98-tool MCP server at https://nandai.org/api/mcp). Maintainer disclosure: @karany97 (Nandai Jewels).
* [MoisesDB](https://github.com/moises-ai/moises-db) — Source separation public dataset by Moises
* [OpenAIR](https://www.openair.hosted.york.ac.uk/) — the Open Acoustic Impulse Response Library (Convolution Reverb Impulse Responses to recreate reverb character of space and equipment/recordings)
* [SpeakerEject Surround Sound Test Files](https://speakereject.com/surround-sound-test/) — Original 5.1 and 7.1 reference files for validating channel routing, with spoken channel IDs and tone-only WAVs. Licensed CC BY 4.0.
