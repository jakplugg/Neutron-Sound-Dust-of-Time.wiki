Modulators are to control the oscillator parameters with envelopes, LFOs, and more. you can get there by pressing the "mod" button and navigate between the modulators by pressing the left encoder. the scan control does not affevt what modulators you are viewing/editing

Modulators are always running

Most modulators have parameter(s) that can also be modulated

Things that can be modulated have a "mod source" switch which contains all the modulators

Not all modulators have a "page" 

### Envelopes(EG) 1-4:  
These are the most complex modulators, but the envelope has a great influence on the sound, and the more you can do, the more likely it is you can get a sound you like.

Left screen button selects the envelope mode.  
With gate, you get Lag, Attack, Hold, Decay, Sustain, and release stages.  
With trig, you get Lag, Attack, Hold, and Decay stages.  
Stage is selected with the left encoder, the time or level value is adjusted with the right encoder.  
(beyond the release stage there is another "stage" that lets you adjust repeats 0-30 or infinite.)

when a stage has modulation by mod, velocity or keyfollow, it is indicated by small letters that appear on the main envelope screen.

Clicking the right encoder brings up a second "stage edit" screen, which lets you adjust the value, shape, modulation source, modulation amount, velocity amount, and key follow amount. you can still navigate between the stages while in stage edit by clicking the left and right screen buttons.

"shape" on attack, decay, and release are a selection of curves. on sustain it is a rising or falling slope, like on the virus synthesizer.

modulation is "bipolar" centered on the set value with a minimum of the shortest possible stage time.  
Keyfollow only modulates the stage to a longer value as the note gets lower.  
Velocity only makes stages shorter as velocity increases. 

### LFO 1-4. 
The LFOs have a selection of "classic" LFO shapes. you can directly enter the frequency and a divider, they can be free running, or you can pick a reset source from the gateBuses. you can set the reset phase. (does not do anything if free running). 

### Chaos 1-2. 
there are 2 chaos generators with separate X and Y outputs. the left encoder selects the type of chaos attractor, and the right controls the rate of movement. 

note: the chaos is not calculated at audio rate, but about 1KHz.  

### Fuser 1-2. 
Fusers let you combine other modulators in various ways.  
(add fuser list here). 

### Extra. 
allows access to some internal values as modulators.  

### Sub. 
The Sub oscillator. you can select the waveform, wave bank (they are the orgone waves), pitch source, and divider.  

note: pitch source is the pitch used as reference. if oscillator 2 was detuned, and you select osc2 as the pitch source, then the sub oscillator will be an exact division of oscillator 2 rather than the global tuning.  


### MSeq 1-2. 
Modulation sequencer. each step can be a fixed value (offset) or any modulator.  
 This can be a bit of a dive, there are 4 lanes, MOD selects a modulator for the step, ATTEN sets the amount (can be inverted), OFFS sets the offset, and GLIDE sets the time each step takes to fade in from the last step. 
You switch between the lanes by clicking the right encoder. using the screen buttons, you can select the gate that advances the sequencer, and the gate that resets it to zero. the length can be changed from 2-16 steps by setting the cursor after the last step.  

note: if you want to modulate pitch, you can use the MSeq as mod source for 1 or both oscillator's quantizer.