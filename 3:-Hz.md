# Hz. 
The Hz pages can be reached by pressing the Hz button, they are screens related to pitch and tuning.
you can navigate through the pages by repeatedly pressing the Hz button or pressing the left encoder.
These pages have a "middle" position on the scan control which allows you to adjust global settings

### Tune:  
Left encoder sets semitone.  
right encoder sets cents.  
screen buttons set octave.

oscillator tuning is "on top" of the global setting, if you had it set to +1 octave in global, and +1 on oscillator 1, then osc 1 will be up 2 octaves and oscillator 2 will be up 1 octave.  

### Modulation/bender/glide:  
On the oscillator screens, you can modulate the left and right oscillator channels frequency independently, the amounts can be cents, semitones, or octaves depending on setting, and indicated like "10c" (10 cents) "4s" (4 semitones) "2o" (2 octaves). the up and down amounts are independent. This modulation is at audio rate, so it can be used for FM.  

On the global screen you can find the glide amount and the bender amount. glide can be different for the 2 oscillators, but they both share glide modulation. modulation should have the amount set to the maximum, and have "max" modulator rather than "off" to work normally. the "k" on the right screen button turns on keyed glide (only works with MIDI).  

you can also set the pitch bender amounts (only works with MIDI). 


### Quantize:  
on the global page you can set the quantizer scale and key with the left and right encoders. There is a special scale called "MIDI-B" which will toggle notes on and off from the "B" MIDI channel.  

On the oscillator's quantize pages, you can select a modulator and amount, as well as select the GateBus which will trigger that quantizer.  

note: there is a third MIDI channel (whichever channel number is after MIDI B) which does transpose. the transpose is applied before the quantizer, so it will stay in key.  