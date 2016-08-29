### AUTOFILTER / FILTERMOD
Use Tone’s AutoFilter class (basically LFO controlled Filter)

### FILTER ENVELOPE
Filter with a graph controlled cutoff frequency. It's a triggered effect, Sources would make a triggerAttack() call on any connected triggered effects.

### PITCHMOD
Use the PitchShifter and apply selectable modes of randomisation or arpeggiation over time with given rate.

### PITCHKEYS
Wrap a keyboard/MIDI controller connected to a PitchShifter to allow for keyboard controlled pitch shifting and harmonies (example: running mic into this could turn your voice into a chord)

### AUTOTUNE
Experiment with polling an input signal’s frequency and PitchShifting to nearest quantised note.
Probably won’t work well but will most likely do something fun.

### WAVETABLE
Use the Web Audio PeriodicWave functions which already exist on oscillator to create an oscillator source which can be passed a “Table” - equations for non-standard waveforms which can either be abstract or synthesise real-world timbres. The block would have a selection of presets which can be cycled through. Here are some existing tables to be used: http://chromium.googlecode.com/svn/trunk/samples/audio/wave-tables/

### WAVEGEN
This is a Wavetable source, but instead of using pre-existing tables, procedurally generates new abstract tables, creating huge potential for oscillator variety.

### GRANULARGEN
Combines SampleGen and Granular - it’s a granular synth with a procedurally generated source sample.

### MUTATOR
Multi-oscillator synth source which procedurally evolves over time. Settable rate of mutation and depth (amount of variance).

### 16 STEP
Peg sequencer with rate setting. Prob hooks up to frequency or playback rate on a source.

### SCREENKEYS
Onscreen keyboard controller.

### XYPAD
Onscreen XY pad controller allowing fluid frequency/playback control.

### MOTIONCAM
Poll a scaled-down render of webcam feed for pixel-variance (with some threshold to allow for light/noise fluctuation). Turn detected motion into mono-keys controller. If we scale the render height to only be a few pixels tall then we’ll primarily get horizontal motion. If we scale the render width to be 72px, we can directly convert pixel data to note data (72 (6 x 12) is 6 octaves, could play with different octave ranges).

### MESSAGE
A block which acts like a post-it note. Drag it to the stage, in it’s options you can type (with a char limit) and it will display a text box coming from the block (similar to the recorder block button). Can be used for instructions/credits etc

### NOT BLOCK
Logic block, opposite of Pulse. Outputs (in power) the opposite of what it receives. If unpowered, it will output power. If powered it will stop outputting power.

### TOGGLE VOID / POWERED VOID
Same as void but toggleable as to whether particles & lasers can pass through. (working well as a ‘kill sequence’ switch).

### TRANSISTER
Behaves as a void normally, but is permeable when powered

### SPARK
Power block used as a sequence starter. No blocks affect it, it will output a pulse of power when clicked by user, or (toggleable in options) when MainScene gets unpaused (ie we’re ready to go after loading from a save).

### TIMER PULSE
Like pulse power but when triggered, it waits for the delay time to pulse

### TIMER TOGGLE
Like toggle power but when triggered, it waits for the delay time to toggle

### SAMPLEPAINT
Experimental source, working similar to SampleGen, but with a rudimentary paint canvas in options, allowing users to physically draw abstract sound sources.

### WAVEFOLD
Harmonic Distortion, used sometimes in modular synthesis. Instead of simply clipping the incoming signal at a threshold (linear distortion), the wave peak gets inverted below the threshold, and can be subdivided into multiple peaks per clip, with the subdivisions having their own settable amplitude. quite difficult but should be possible with the waveshaper node.

### ROVER
An experimental smart effect which looks up all editable numeric parameters in it’s audio chain and starts to procedurally evolve them over time, like having a robot automatically mess with all the effect sliders, leaving you free to do other stuff. Rate and Depth options.

### COMPRESSOR
Dynamic Compressor block useful for boosting drums and voices.

### PANNER / BALANCE
A L/R panner block.

