### Why not PJRC audio library?
There are a few reasons.  
 
1: Some DoT code was based on the "Orgone accumulator" module which was developed before the audio library was released. (this "reason" could also be called "laziness").   

2: The audio library has a nice selection of synthesizer parts, but they are all quite standard, It would have meant creating many new ones.

3: Although it might be "less efficient" because of caching, I prefer the audio chain to be calculated every sample. This makes it easy for modulators, gates and oscillator events to "happen" right at the time they need to affect each other. It would be very difficult to keep track of them when they are generated in blocks which might be out of order. 

Think of a trigger (triggers are also generated when a gate rises). the trigger could start envelopes or reset LFOs. In DoT The trigger only exists for 1 sample. everything that needs it will "see" it and react during that 1 sample. Everything stays synchronized.  

### How does the timing work?
There is a hierarchy of interrupt timers.  
Highest priority timer. 44100Hz. this is the audio interrupt (ARM FIQ, fast interrupt). Oscillators, FX, Modulators, mixing, Gates/triggers, Reading ADCs, and sending the results to the DACs. The percent of available cycles is what is displayed on the oscillator mode screen. the higher it gets, the fewer cycles are left for everything else. If you set the 2 oscillators to "heavy" ones such as swarm or orgone x3, then use "heavy" FX like phaser, filter, or resonator, then a bunch of more minor cycle eaters, you might get it over 90% which could drop FPS to 10 or less. playing notes uses a little more as well because idle envelopes use fewer cycles than active ones. I have done a lot of testing and optimization to minimize the possibility of a patch being too much and locking up the module, but i can not test the millions or billions of possible patches, therefore auto save and save will not work over 92%

The control loop. about 1000Hz. Read and make sense of the control inputs, convert voice data in to smaller chunks for the Audio ISR to use. the MUX is switched by this as well, some calculations are only done once per MUX time slot. this loop uses a maximum of about 1/8 it's available cycles

The "Main" loop. 10-40Hz this gets the meagre cycles left over from Audio and control loop. It draws and outputs the screens as fast as it can, this rate is "FPS". things that blink and count down are timed here, so popups will last longer when the load is heavy.

There is a MIDI ISR at about 3300Hz, all it does is check if a MIDI message was received. 

There is an asynchronous gate input pin ISR for the 2 gates, all it does is set "gate happened" to 1 so it can be acted on by the gate processing of the next sample. 

Most of this goes against advice and normal programming practices, but it gets a lot out of the little teensy 3.6. 
86% memory used as of 0.9.9B 




