Welcome to the Gugusse-Roller wiki this is a re-mux using community data sourced by Harry Munday (harry@opcomedia.com) for ease of acsses.

This is a full set of re-worked practical documentation. 

Mainly covers the Gugusse Roller Compact, a smaller 3D printed core.


# What is this?


A film scanner based around DIY fabrication via 3D printing, 1 cheep PCB board.

Format: 12-bit DNG (Lossless RAW) 

Its limited to the breadboard style sensor modules that can be deployed with the Rasberry Pi4 SOC, currently using a 12mp Sony IMX sensor, but could be speed up in the future with a Global Shutter Sensor for continous motion capture, rather then 1 fps frame advnace that it uses currently.


# How Does it work 


Frame by frame scanning using stadard sensors.

`DNG Frame Capture` --> `Image Sequence` --> `Confrom to 12/16/18 or 24fps etc` --> `Sync Frame to Image` --> `Convert & Sync Audio` --> `Final Video`


# Supported Formats 


Currently the project has support for 5 gate types.

`8mm` / `Super8` / `[9.5mm Pathex](https://en.wikipedia.org/wiki/9.5_mm_film)` / `16mm` / `35mm`

Plans for 70mm? no clue for now but would be nice!


# GUI Control Interface


![image](https://github.com/harrypm/Gugusse-Roller/assets/56382624/3e5adebc-2380-4a25-b79f-61caa2c3d94a)


# Gugusse Compact


![image](https://github.com/harrypm/Gugusse-Roller/assets/56382624/9456bf54-fd31-4831-832f-d31bddc8e8a4)

![image](https://github.com/harrypm/Gugusse-Roller/assets/56382624/1a91fd97-057a-4aaf-9778-e307d8c5e316)


# Gugusse Roller Orignal


![image](https://github.com/harrypm/Gugusse-Roller/assets/56382624/a4e2db67-83d6-40c3-9106-fcfb561b7e23)

