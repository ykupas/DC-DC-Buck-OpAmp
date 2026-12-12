# DCDC-Buck-Converter

Qspice simulation of a DC-DC Buck Converter (32V to 5V @ 5A max) using analog eletronics.

## Triangle Wave Oscilattor

Frequency in 20kHz. Capacitor C1 and R5 sets the frequency. Last stage is only for amplificate. 

![results-Vtri](img/results-Vtri.png)

## Compensator Type III

From Power Stage Designer (Texas Instruments), using TL074 as compensator and TL431 as voltage reference.

![results-Verr](img/results-Verr.png)

## Complete Circuit

Undershoot of 4.65V (0.35V - 7% of 5V), overshoot of 5.4V (0.4V - 8% of 5V), and 0.2ms for stabilization of step load response (2.5A@0ms->5A@5ms->2.5A@8ms).

![results](img/results.png)

32V source is a PULSE source that starts in 1us. The circuit takes 1ms to get 5V converted on Vout.

![results-1](img/results-1.png)


# KiCAD project

## Schematics

![Block-Diagram](img/Block-Diagram.png)

## Plant

![Plant](img/Plant.png)

## Input

![Plant](img/Input.png)

## Output

![Plant](img/Output.png)

## Controller

![Plant](img/Controller.png)

## Compensator

![Plant](img/Compensator.png)

## PCB

![Plant](img/3D.png)

## Results

![Tek000_001](img/Tek000_001.png)

![Tek000_001](img/Tek000_002.png)

## Thermal Simulation

Real PCB.

![real-pcb](img/DC-DC-Buck-OpAamp-3A.jpg)

Thermal simulation using KiTherm.

![thermal-sim](img/DC-DC-Buck-OpAamp-3A-Simulation.png)

Real thermal image.

![thermal-image](img/DC-DC-Buck-OpAamp-3A-Thermal.jpg)