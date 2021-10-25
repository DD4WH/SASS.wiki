This is a DIY stereo microphone array with a self-built preamp and a self-built low noise power supply.

I use it for two purposes:

1.) Lightweight field recording with my Android phone

2.) Permanent ornithological monitoring with BirdNET-Pi

![](https://user-images.githubusercontent.com/14326464/138738532-683b8407-de9f-4c59-bab1-38e3cacf5ced.png)


MICROPHONES:
* EM 272 with low self-noise: they have the lowest noise when the bias voltage is about 8 to 9 Volts

PREAMP:
* this is more a driver than a preamp, it has only 10dB of gain, but is ultra-low-noise
* it was designed by ESP: https://sound-au.com/project93.htm
* please support ESP by buying their products, they also sell a PCB for this preamp!

USB AUDIO INTERFACE WITH STEREO MIC INPUT:
* most cheap USB audio interfaces are MONO input, so whatch out for what you buy!

POWER SUPPLY:
* best is a 9 Volt battery, it is superduper low noise
* if using a power supply, it has to be a very low noise type
* always use an additional lowpass filter at the Vcc input of the preamp: I used a 10 Ohm resistor and 470µF electrolytic cap --> very quiet power now
* again: ESP has a perfect solution: https://sound-au.com/project05d.htm
* please support ESP by buying their products, they also sell a PCB for this power supply!

I modified an existing cigar box to take the two microphones. This corresponds to a Stereo AB40 setup, which captures stereo soundscapes quite nicely (but not nearly as good as a SASS :-)).



