# Hairless MIDI <-> Serial Bridge (Multiport version)
## What is this?
This is a fork from [Hairless MIDI<->Serial Bridge](http://projectgus.github.io/hairless-midiserial/). While the purpose of the original Hairless MIDI<->Serial Bridge is to connect serial devices like Arduinos, this fork aims to connect MIDI sound module such as Roland Sound Canvas series and YAMAHA MU series via serial port.

Roland Sound Canvas series and YAMAHA MU series support controlling multi-port (16 parts per port) via single serial port connection. So this fork adds support for the multi-port.

Hairless MIDI<->Serial Bridge assumes to be used with virtual MIDI ports.
In Windows, you can use [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) to create virtual MIDI ports.
In OS X, use IAC Driver. For Linux, MIDI Through port, such as `14:0 Midi Through` can be used.

The flow of the MIDI signal is as follows.

[MIDI Application]->[loopMIDI]->[Hairless MIDI<->Serial Bridge]->(Serial port)->[MIDI Sound Module]

![image](https://user-images.githubusercontent.com/32232575/66263220-d2d52d00-e829-11e9-9085-da1e828cf21c.png)

## Screenshots
### Windows
![image](https://user-images.githubusercontent.com/32232575/66263465-fd28e980-e82d-11e9-9077-8fb201099be8.png)
### Linux
![image](https://user-images.githubusercontent.com/32232575/66263418-7ecc4780-e82d-11e9-918f-cde062ffb0ed.png)
### OS X
![image](https://user-images.githubusercontent.com/32232575/66536424-de8d6000-eb57-11e9-91e2-22dd6ea378ac.png)

## Downloads
* [Windows (v0.4 mod.8)](https://github.com/tyan0/hairless-midiserial/releases/download/mod8/hairless-midiserial-0.4-mod8-Windows.zip) Revised 17 Mar. 2022, (fix foreach issue)
* [Windows XP (v0.4 mod.8)](https://github.com/tyan0/hairless-midiserial/releases/download/mod8/hairless-midiserial-0.4-mod8-WinXP.zip)
* [OS X (v0.4 mod.8)](https://github.com/tyan0/hairless-midiserial/releases/download/mod8/hairless-midiserial-0.4-mod8-MacOS.zip)
* [M1 Mac (v0.4 mod.8) \[arm64\]](https://github.com/tyan0/hairless-midiserial/releases/download/mod8/hairless-midiserial-0.4-mod8-M1Mac.zip) (not tested)
* [Old Mac (v0.4 mod.8) \[ppc\]\[i386\]](https://github.com/tyan0/hairless-midiserial/releases/download/mod8/hairless-midiserial-0.4-mod8-OldMac.zip)
* [Linux (v0.4 mod.8)](https://github.com/tyan0/hairless-midiserial/releases/download/mod8/hairless-midiserial-0.4-mod8-Linux.tgz) (not statically linked against Qt)
* [Old Linux (v0.4 mod.8) \[Debian wheezy\]](https://github.com/tyan0/hairless-midiserial/releases/download/mod8/hairless-midiserial-0.4-mod8-OldLinux.tgz) (not statically linked against Qt)
