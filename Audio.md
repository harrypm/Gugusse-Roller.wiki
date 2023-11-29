# Audio on Film

<img src="https://github.com/harrypm/Gugusse-Roller/assets/56382624/097da0ad-7519-4519-9317-b19f37d378b0" width="358" height=""><img src="https://github.com/harrypm/Gugusse-Roller/assets/56382624/371f84e9-25f2-4a7e-a5c6-5bdb13ab8602" width="200" height="">


Audio comes in 4 forms.

- External - This is CD/DVD for Imax 70mm today or even ADAT/HiFi Cassetes etc.

- Optical - Waveform is embedded off to the side of the picture image frame.

- Digital Optical - QR Code data block style encoding of Dolby DTS sound and data or even PCM data.

- Magnetic - Like a VHS/Cassete tape using linear magnetic edge tracks on the side edge of the film.


# Optical Handling 


Today we use a software called [aeo-light](https://github.com/usc-imi/aeo-light/releases) which works on the image sequence.

![image](https://github.com/harrypm/Gugusse-Roller/assets/56382624/ee4601ef-4ba9-4488-9f26-195a72448a1a)



# Magnetic Handling 

![Film-formats-usages](https://github.com/harrypm/Gugusse-Roller/assets/56382624/8e157066-f536-41a3-bbc7-d767f12c2b0b)
![images](https://github.com/harrypm/Gugusse-Roller/assets/56382624/ccb90a8f-26be-4738-99b4-3a5b762f3c67)

8mm / Super8 sound decks which normally do medium trasfer to Composite 625/525 line analouge video or telecine units.


# External Handling 


If this is optical disc just dump the data to a ISO file.

If this is linear tape, then capture via a clean cassete deck in 48khz 32-bit float via modern recorders such as a Zoom F3.


## Dolby Digital

[HPS-4000 DOLBY SR-D DIGITAL Format PDF](https://web.archive.org/web/20210212020654/http://www.hps4000.com/pages/digital/dolby_sr_d_digital.pdf)

Starting circa 1984

Dolby Digital AC-3 uses a QR code in the sprockets, binary 18-bit 48khz 6-channel digital audio streams.

Denis Carl Notes:

I've made my first baby step in trying to extract sound from pictures of 35mm's Dolby Digital track, I counted the bits by manual alignment of guides with Gimp

First conclusions:

it's a 76 rows x 76 rows of bits of per square.

(8x8x4) 256 bits are used by the 4 corner markers

(12x12) 144 bits are used by the center dolby logo

76 x 76 - 256 - 144 = 5376 bits per square

4 squares / frame and 24 fps = 516096 bits/s  (or 504Kb/s)

How much of it is error correction? no idea yet.

Picture is probably left-right inverted, so I'll have to take this into account.

damn lens is not flat enough, I barely could align manually all guides, I will have to figure out a way to flatten it more before sampling... or sampling by smaller chunks with local re-alignment....
Anyone that has supplemental specs information about this data will be more than welcome to share it!

## Sony Dynamic Digital Sound (SDDS) 

Info yet to be added
