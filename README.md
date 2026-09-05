# LED Chaser

A simple 10-LED chaser circuit built around two classic ICs: the **NE555 timer** and the **CD4017 decade counter**.

The NE555 generates the clock signal, while the CD4017 uses that signal to drive the LEDs one after another, creating the classic LED chaser effect.


![Final](Resources/20260905_172528.jpg)

## Samples

![Sample](Resources/inmadesample.png)


![Software](Resources/soft.png)

## How It Works

The circuit is based on two main ICs:

* **NE555P**: configured as an astable oscillator to generate the clock signal
* **CD4017**: counts the clock pulses and activates each output sequentially

A potentiometer is used to adjust the frequency of the 555 timer, allowing you to control how fast the LEDs chase each other.

## Bill of Materials

| Quantity | Component          |
| :------: | :----------------- |
|    10    | 3mm LEDs           |
|     1    | 50kΩ Potentiometer |
|     1    | 470Ω Resistor      |
|     1    | 1kΩ Resistor       |
|     1    | 0.01µF Capacitor   |
|     1    | 1µF Capacitor      |
|     1    | CD4017 IC          |
|     1    | NE555P IC          |

## Features

* 10 sequential LEDs
* Adjustable chase speed
* Simple through-hole design
* Built using widely available components
* Great beginner electronics project
* Custom PCB design
