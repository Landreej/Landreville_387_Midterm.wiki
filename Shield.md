## **SHIELD:**

![Image of Adafruit "Music Maker"](http://www.tinyosshop.com/image/cache/data/ARDUINO/Shield/G54DC5C9C92DA2-1-600x600.jpg)

The Adafruit “Music Maker” consists of a VS1053B Codec Chip, a TPA2012 Amplifier, a Micro SD Slot, and a 3.5mm Headphone Jack. The VS1053B Codec chip is able to read digital data files from the Micro SD slot and convert them to analog signals to be sent to the amplifier. The TPA2012 amplifier chip takes these analog signals and amplifies them, then sends them to the speakers. For my project, I am using 8 Ohm Realistic Minimus 7’s which cover a broad range of the audio spectrum (50 – 20k Hz) and reach a reasonable listening level when paired with the TPA2012 Amplifier. I chose these speakers because of their small size and portability, and usefulness in many situations.

The VS1053B codec chip is able to decode a variety of file formats, including:
* MP3
* AAC
* Ogg Vorbis
* WMA
* MIDI
* FLAC
* WAV

It is also able to record new files, however I did not cover that in my project.

The TPA2012 Amplifier is rated at 2.1 Watts per channel into 4 Ohm with 10% Total Harmonic Distortion (THD) at 5 Volts. This is not much power and not great quality, but I found that at most volumes it wasn’t a bother. Given that I am using 8 Ohm speakers, and prefer to keep the THD to a minimum, I estimate that I am only using around half of a watt per channel.
The built-in Micro SD socket can only read files from a FAT16 or FAT32 file system. It also only reads 8.3 names. 8.3 stands for “8 letters dot 3 letters” i.e. track001.mp3. This is a limitation to some extent, but ended up not being a problem once everything was formatted correctly.

### [Continue to Code Overview!](https://github.com/Landreej/Landreville_387_Midterm/wiki/Code-Overview)
