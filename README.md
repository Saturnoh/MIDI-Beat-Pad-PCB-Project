# MIDI Beat Pad V1

## Project Goal
* The primary objective was to build a functional beatpad device. 
* A major focus of the project was learning how to design a custom PCB and successfully package it into a working product.

## Hardware & Components
* **Microcontroller:** Teensy 4.0.
* **Display:** 2.4-inch SPI TFT LCD Display (ILI9341, 240x320 resolution).
* **Power System:** 3.7V 2000mAh LiPo battery paired with an Adafruit PowerBoost 1000C charger.
* **Inputs/Outputs:** MCM Electronics SPST push buttons, a breadboard-friendly SPDT slide switch, and a Texas Instruments PCF8574N I2C I/O Expander.
* **Custom Parts:** A custom-designed PCB (100x100mm) and a fabricated 3D shell to house the components.

<img width="816" height="627" alt="image" src="https://github.com/user-attachments/assets/459f7019-a77e-4746-a6d1-816a572a6085" />


## Software & Libraries
* The system relies on several core libraries: `SPI`, `Wire`, `Adafruit_GFX`, `Adafruit_ILI9341`, and `Adafruit_PCF8574`.

## Development Iterations
* **Input Design:** An initial button matrix concept was scrapped to avoid excessive soldering and debouncing issues. Instead, the buttons route through an I2C GPIO expander. Software-based debouncing was implemented by adapting logic from the ezButton library.
* **Audio System:** The initial audio setup failed to support multiple channels with Teensy audio libraries. The design pivoted to using `tone()` libraries outputting to two passive speakers. The final output was limited to two channels due to time constraints.
* **PCB Revisions:** The custom PCB went through four iterations. Early versions suffered from poor space efficiency, wrong port orientations, and confusing layouts. The final iteration resolved these issues and optimized the layout into a 100x100mm footprint to qualify for faster, cheaper manufacturing via PCBWay.

## Skills Acquired
* Extensive knowledge of PCB design, including routing traces, understanding 2-layer boards, using vias, creating footprints, managing copper fills, and running Design Rule Checks (DRC).
* Improved CAD modeling, component sourcing, and a practical understanding of debounce circuits and audio amplification.


<img width="719" height="959" alt="image" src="https://github.com/user-attachments/assets/bb3c7cb3-cd36-4381-b5ee-87e4913cc65e" />
