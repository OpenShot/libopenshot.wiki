## This document is a work in progress...

This document contains all the steps needed to update the JUCE source files contained in libopenshot. JUCE is an audio framework for recording, effects, and playback, and is used by libopenshot for those purposes. JUCE ships with an executable (Projucer) designed specifically to update itself (the JUCE source files). Then we usually apply a small set of changes needed for successful compilation on our build servers.

## 1. Download Latest JUCE
First, let's grab the [latest version](https://shop.juce.com/get-juce/download) of JUCE. Extract this *.zip file into a folder with this path: `/home/USER/JUCE/`. 

## 2. Build Projucer Executable
Next, we need to actually build the `./Projucer` executable ourselves (with GPLv3 mode enabled). The `./Projucer` executable which comes prebuilt will not allow GPLv3 usage. Run the following commands:

```
cd ~/JUCE/extras/Projucer/Builds/LinuxMakefile
JUCER_ENABLE_GPL_MODE=1 make
```
