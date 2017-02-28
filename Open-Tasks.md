The following list shows the open tasks in welle.io. If you like take a task, fork welle.io and send me a pull request.

GUI
---
* Translate GUI into other languages
* Add manual channel setting
* Improve responsive design
* Refractor gui.cpp (a more clean code is needed)

Input device
---
* ~~Make rawfiles configurable by command line~~ [done 20170219]
* ~~Rename dabstick to rtlsdr~~ [done 20170219]
* Implement a SNR based auto gain for dabstick  
The default rtlsdrs auto gain performance is very bad for strong signals. This can result in a overload of the RF part and thus bad ADC values.
* Add airspy from qt-dab and remove QT widgets
* Implement a more generic interface to configure the input devices (some input devices need configuration that other don't need)
* Implement an auto select of found input device (a user should not set the input device, its easier for all)
* Add support for SoapySDR! https://github.com/pothosware/SoapySDR/wiki
* Add airspy support

Back-end
---
* ~~Remove GUI_3 ifdefs~~ [done 20170219]
* ~~Remove warnings~~ [done 20170219]
* ~~Remove portaudio and use QAudioOutput instead~~ [done 20170216]
* Move dablins PAD decoder sources from the gui folder direct to backend/data
* Remove dab-rpis PAD decoder because it's buggy
* Maybe use more code from dablin (https://github.com/Opendigitalradio/dablin)
* Improve DAB null frame detection (time synchronization)  
The current algorithm detects null frames even if there is no signal.
* Improve DAB frequency shift detection (frequency synchronization)  
The current algorithm calculates sometime the wrong frequency shift