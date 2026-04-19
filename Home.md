# Welcome!
Welcome to the 2024-logger-frontpanel wiki!

## Hardware Development
The hardware for this system consists with based on Raspberrypi pico.   
But the system currently have no more ports for additional component, it must add dedicated unit for extend.   

Japanese:   
このプロジェクトでのハードウェアはラズベリーパイピコをベースとして構成されています。
しかし、現状ではメインのラズベリーパイピコ上に新たな部品を取り付けるためのポートが残されていないため、拡張するためには新たな別ユニットを取り付ける必要があります。

<img width="483" height="433" alt="2025_overview" src="https://github.com/user-attachments/assets/68df89b5-1d83-471c-9835-9696a06b48ad" />

### History of Hardware Project
The Logger or handmade ECU project has been started since 2023.   
Initially we developed the logging system that has no User Interface (just write to log file on SD Card).   
These system sense data to log it with following methods:
- Temperature and Humidity sensor: I cant remember it... (It seems [DHT11](https://akizukidenshi.com/catalog/g/g107003/) ?)
- Engine injection timing: sense injection power line with directly on MCU I/O or isolated I/O with photo-coupler
- RPM: Sense with micro-switch by the wheel.
- Engine temperature: Sense with thermo-couple.

I restructure this system due to high risk on maintenance.   
- Engine injection power line has very high current when working. This sometime breaks photo-coupler or MCU I/O.
- Engine temperature: thermo-couple needs amp. This part is expensive and thermo-couple sometime break with the engine oil or other reasons.
- SDCard: SDCard (or its filesystem) sometime break with the power life-cycle or noises. 

### For mode details...
See [Hardware Development](./Hardware-Development) page.

## Software
The software was written in micropython for Raspberrypi pico.   
I highly recommend to read [micropython Wiki](https://docs.micropython.org/en/latest/rp2/quickref.html) ([Unofficial? Japanese Wiki](https://micropython-docs-ja.readthedocs.io/ja/latest/rp2/quickref.html)).   
For other reference, please see [Software References](./Software-References) (please update this when update library inventory.)   

### For more details...
See [Software Developmnt](./Software-Development) page.