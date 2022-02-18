### Why not PJRC audio library?
There are a few reasons.  
 
1: Some DoT code was based on the "Orgone accumulator" module which was developed before the audio library was released. (this "reason" could also be called "laziness").   

2: The audio library has a nice selection of synthesizer parts, but they are all quite standard, It would have meant creating many new ones.

3: Although it might be "less efficient" because of caching, I prefer the audio chain to be calculated every sample. This makes it easy for modulators, gates and oscillator events to "happen" right at the time they need to affect each other. It would be very difficult to keep track of them when they are generated in blocks which might be out of order. 

Think of a trigger (triggers are generated when a gate rises). the trigger could start envelopes or reset LFOs. In DoT The trigger only exists for 1 sample. everything that needs it will "see" it and react during that 1 sample. Everything stays synchronized.  




