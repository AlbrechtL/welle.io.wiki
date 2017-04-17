The following list shows the open tasks in welle.io. If you like take a task, fork welle.io and send me a pull request.

General
------
- [ ] Create an Ubuntu Snap (https://www.ubuntu.com/desktop/snappy)
- [ ] Create an Android build
- [x] Create OSX build
- [x] Create [AppImage](http://appimage.org/)
- [ ] Add something to auto play a station (https://github.com/AlbrechtL/welle.io/issues/37)

GUI
---
- [x] Translate GUI into other languages
- [ ] Add manual channel setting
- [ ] Improve responsive design
- [x] Refractor gui.cpp (a more clean code is needed)
- [x] Filter (e.g. running average) the spectrum viewer
- [ ] Display of CIR and TII in the expert mode
- [ ] Display of MER (There is an example in gr-dab that can calculate MER, but it gives a value in % and not in dB.)
- [ ] Display of the AAC profile in expert mode (https://github.com/AlbrechtL/welle.io/issues/48)
- [ ] Show IQ constellation chart in expert mode (https://github.com/AlbrechtL/welle.io/issues/28)

Input device
---
- [x] Make rawfiles configurable by command line
- [x] Rename dabstick to rtlsdr
- [x] Implement a new auto gain for rtlsdr  
The default rtlsdrs auto gain performance is very bad for strong signals. This can result in a overload of the RF part and thus bad ADC values.
- [x] Add airspy from qt-dab and remove QT widgets
- [x] Implement a more generic interface to configure the input devices (some input devices need configuration that other don't need)
- [x] Implement an auto select of found input device (a user should not set the input device, its easier for all)
- [x] Add support for SoapySDR! https://github.com/pothosware/SoapySDR/wiki
- [ ] Make SoapySDR input usable for other devices than LimeSDR (needs antenna setting to be user-settable)

Back-end
---
- [x] Remove GUI_3 ifdefs
- [x] Remove warnings
- [x] Remove portaudio and use QAudioOutput instead
- [x] Move dablins PAD decoder sources from the gui folder direct to backend/data
- [x] Remove dab-rpis PAD decoder because it's buggy
- [x] Improve channel scan (https://github.com/AlbrechtL/welle.io/issues/16)
- [ ] Maybe use more code from [dablin](https://github.com/Opendigitalradio/dablin) (https://github.com/AlbrechtL/welle.io/issues/8)
- [ ] Improve DAB null frame detection (time synchronization)  
The current algorithm detects null frames even if there is no signal.
- [ ] Improve DAB frequency shift detection (frequency synchronization)  
The current algorithm calculates sometime the wrong frequency shift