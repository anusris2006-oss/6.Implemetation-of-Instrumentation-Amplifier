# 6.Implemetation-of-Instrumentation-Amplifier
**Aim:**
To implement Instrumentation-Amplifier-using-Op-amp

**APPARATUS REQUIRED:**
```
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	2
4.	Op-Amp	µA741	3
5.	Bread Board		1
6.	Resistors	1K,10K,2.2K	1,4,2
7.	Connecting wires and probes	As required	
```
**THEORY:**

An instrumentation amplifier is the intermediate stage of a instrumentation system. The signal source of the instrumentation amplifier is the output of the transducer. Many transducers output do not have the ability or sufficient strength to drive the next following stages. Therefore, instrumentation amplifiers are used to amplify the low-level output signal of the transducer so that it can drive the following stages such as indicator or displays.
The major requirements of a instrumentation amplifier are precise, low-level signal amplification where low-noise, low thermal and time drifts, high input resistance & accurate closed-loop gain, low power consumption, high CMRR & high slew rate for superior performance.
The output of Instumentation amplifier is given by
            Vo = RF/R1[1+ 2R’/R][V2-V1]
 

  
**PROCEDURE:**

1.	Select the entire resistor with the same value. Let R be the gain varying resistor with different values of resistance for simplicity let R be a constant value.
2.	Connect the circuit as shown in the circuit diagram.
3.  + Vcc and - Vcc supply is given to the power supply terminal of the Op-Amp IC.
4.	Give the input V1 and V2 to the non-inverting terminals of first & second op-amp respectively.
5.	By varying the value of RG, measure the output voltage for common mode and differential mode operation. Since RG is selected as constant value, provide different input value of V1 and V2.
6.	Check the theoretical value with the experimental value.
7.	The output voltage is obtained in the Multimeter and the input and output voltage waveforms are plotted in a graph sheet.


  **CIRCUIT DIAGRAM**
<img width="1599" height="1039" alt="image" src="https://github.com/user-attachments/assets/40d0abb0-91a2-4783-b345-9b692364f9dc" />


  **MODEL GRAPH:**
<img width="1475" height="1080" alt="image" src="https://github.com/user-attachments/assets/4e87a6b9-3236-4335-bc23-ec237659b767" />


  **TABULATION:**
 <img width="1566" height="1080" alt="image" src="https://github.com/user-attachments/assets/6498a9ec-67ac-4025-8c22-e8423606a73a" />


**MODEL CALCULATION:**
<img width="1457" height="301" alt="image" src="https://github.com/user-attachments/assets/9d395a84-feba-485c-ae36-52098ecfe3ce" />

**GRAPH:**
<img width="1296" height="1600" alt="image" src="https://github.com/user-attachments/assets/1e3a8d34-24a0-4297-8315-e48ee61e97bc" />



**RESULT:**
Thus a Instrumentation Amplifier was implemented using op-amp IC 741.
 

