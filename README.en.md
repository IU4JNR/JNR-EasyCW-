# JNR EasyCW

[Italiano](README.md)

A Windows 11 program for learning Morse code (CW), receiving and sending, with a paddle, straight key or bug connected to an Arduino Uno, a Raspberry Pi Zero or an RP2040-Zero board.

## [⬇ Download the latest version](https://github.com/IU4JNR/JNR-EasyCW-/releases/latest)

Download **JNR-EasyCW-Setup.exe** and open it. You need neither administrator rights nor any other software. The file is not digitally signed, so Windows may show "Windows protected your PC": choose *More info → Run anyway*.

The installation includes the program, the code for Arduino, Raspberry Pi Zero and RP2040-Zero, and the guides in five languages. Open the guides and the board files from *Settings → Adapter and guides*.

## Features

- **Receiving**: Koch lessons with Farnsworth spacing, one character at a time, groups, words, callsigns and a review of your hardest characters
- **Hard to identify?**: choose the pairs of characters you mix up, such as S and H or 7 and 8. The program sends 10, 15, 20 or 25 real callsigns containing them, at speeds that vary between the minimum and maximum you set. It shows every mistake and brings the missed callsigns back later, until you identify them
- **Sending**: decodes what you key, points out mistakes and rates your spacing
- **Progress**: a percentage for every character, your latest exercises, and *Chart and trend*, which tells you whether you are getting better or worse and forecasts where you will be in the coming weeks
- **Keys**: iambic A and B paddles, straight key, bug. Without an adapter: left Ctrl = dit, right Ctrl = dah
- **Transceiver-style panel**: tuning dial for character and effective speed, knobs for speed, tone and volume, needle meter, punctuation switch
- **Five languages**: Italian, English, Spanish, French and German. Follows Windows, or choose in Settings
- **Updates**: tells you when a new version is out, then downloads and installs it when you confirm. *Check for updates* checks right away; the check at startup can be turned off in Settings

Your settings and progress stay on your PC, in `%APPDATA%\JNR EasyCW\dati.json`. The program uses the Internet to ask GitHub whether there is a new version and, only when you ask it to, to download the Master.dta callsign list from [supercheckpartial.com](https://www.supercheckpartial.com). You can also open a Master.dta or Master.scp file you already have.

## Common problems

| Problem | What to do |
|---|---|
| Port busy | Close the Serial Monitor in the Arduino IDE |
| Adapter not found | Choose the COM port in Settings: the automatic search only tries Arduino, CH340, and Raspberry Pi and RP2040 boards set up with the guides |
| Delayed tone | Use wired headphones, not Bluetooth |
| One dit becomes two | Look at *Last press* in Settings: release sooner or lower the character speed |
