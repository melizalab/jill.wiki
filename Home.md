**JILL** is a system for auditory behavioral and neuroscience experiments. It
consists of several independent modules that can present stimuli, detect
vocalizations, and record data. Modules can be connected to send and receive
sampled data (e.g., audio or neural waveforms) and event-time data (e.g. action
potentials, stimulus onsets and offsets) in a low-latency, real-time framework.
This modular design provides great flexibility in running closed- and open-loop
experiments.

## Installation

**JILL** should work on any system that can run JACK. Some compiling from source
is required, so you will need a reasonably modern C/C++ compiler.

* [[Debian|Debian Installation]]
* [[OS X|OSX Installation]]
* [[Windows|Windows Installation]]

## Tutorials

* [[Setting up JACK]]
* [[Stimulus Presentation]]
* [[Basic Recording]]
* [[Triggered Recording]]
* [[Recording Stimulus-Evoked Activity]]

## Topics

* [[Multiple Hardware Devices]]
* [[Network JACK]]
* [[Other JACK clients]]
* [[Basic Signal Processing]]
* [[Performance and Stability]]
* [[JILL ARF files]]

## Resources

* [JILL specification](https://github.com/dmeliza/jill/blob/master/doc/specification.org)
* [JILL implementation notes](https://github.com/dmeliza/jill/blob/master/doc/mainpage.md)
* [JACK website](http://www.jackaudio.org)
* [Notes on optimizing Linux systems for realtime audio processing](http://wiki.linuxaudio.org/wiki/system_configuration)
* [Notes on latency in JACK](http://apps.linuxaudio.org/wiki/jack_latency_tests)
* [JACK driver for the Intan RHD2000 eval board](https://github.com/dmeliza/jack_rhd2000) (under development)
