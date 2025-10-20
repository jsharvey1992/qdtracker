# Quick & Dirty Tracker

Quick & Dirty Tracker is a music tracker for Windows and Linux that is entirely self-contained. Instead of using plugins like VST and CLAP, QDTracker has its own built-in wavetable synthesizer and sampler ready to use, in addition to a multitap delay reverb and a low/high-pass filter.

Its GUI is written in C++ with Dear ImGui with the separate sequencer and synthesizer backend written in C for portability. This backend is in the QDSynth repo. It's designed to be fast and largely platform-agnostic, so it uses SDL3 as its middleware.
