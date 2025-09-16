Design a fully differential folded cascode single-stage opamp
Contets: 1. Introduction 
         2. DC Analysis
         3. AC Analysis
         4. Transient Analysis
         
1. Introduction: First we need to know full differential and differential amplifier difference.full
 differential amplifier means double ended output ,where as differential am
plifier is single ended output.For gain stage we go for the telescope op amp
 but ,we have some issues in that ,one is have very less output swing and
 second is we have difficulties use for the unit gain op amp configuration. So
 we are going to the use the Folded cascode structure In structure is same as
 telescope ,but connected two transistors as parallel to the top PMOS and we
 use give tail current to parallel connected transistors .By using this structure
 ,we are going to reduce the one mosfet in the stack,so we have little bit more
 OCMR compared to the telescope.Due to this we can use it for unit gain
 configuration.   The "folding" technique allows the input and output transistors
 to operate at different voltage levels which provides a wider input common-mode range compared to a telescopic cascode amplifier.
 This means the amplifier can handle a larger range of input voltages while maintaining its performance.

<img width="578" height="465" alt="image" src="https://github.com/user-attachments/assets/21ee967a-46b2-4026-be8a-194b6c45a7ac" /> 
 Figure1: fully differential folded cascode single stage OPAMP



 3. DC Analysis :

 DC analysis determines the bias points of all transistors in the circuit.
  The main goal is to ensure that all transistors are in the desired region of operation
(typically the saturation region for MOSFETs in analog circuits) to achieve high gain and proper signal handling.
This involves setting all AC input signals to zero and analyzing the circuit using only the DC voltage and current sources
    Schematic
    <img width="874" height="639" alt="image" src="https://github.com/user-attachments/assets/d4e197f4-6631-4b02-9d5f-09aecffef8b5" />
    Figure2:schematic of DC analysis of folded cascode amplifier
    
 <img width="1033" height="551" alt="image" src="https://github.com/user-attachments/assets/3e751866-dbbd-4192-967b-c5eb1ef855d4" />
Figure3:DC analysis of voltages folded cascode amplifier

<img width="1029" height="552" alt="image" src="https://github.com/user-attachments/assets/96777ea2-c016-476e-99d0-28faf42f8b85" />
 Figure4: DC analysis of currents folded cascode amplifier


3.AC Analysis

AC analysis, or small-signal analysis, determines the amplifier's response to small, time-varying signals.
It focuses on the circuit's frequency-dependent behavior and its ability to amplify the input signal.
This analysis is done by replacing the transistors with their small-signal models.
The DC sources are set to zero, and the circuit is analyzed for small-signal gain,nput/output impedance, and frequency response.

<img width="885" height="624" alt="image" src="https://github.com/user-attachments/assets/20d1910a-a4bc-4be9-be0d-da5fd3338c4c" />
 Figure5: schematicofACanalysisof foldedcascodeamplifier

<img width="883" height="471" alt="image" src="https://github.com/user-attachments/assets/4f995965-f093-4d63-945f-8e1e4d017c0f" />
Figure6: AC analysis of folded cascode amplifier


4.Transient Analysis

Transient analysis investigates the amplifier's response to a time-varying input signal over a period.
 This analysis simulates the circuit's behavior over time when subjected to a time-dependent input, such as a step voltage
 Schematic
 
 <img width="1044" height="767" alt="image" src="https://github.com/user-attachments/assets/a6dc7d75-f1a6-4f59-94c8-1452abf98ce7" />


 <img width="1023" height="548" alt="image" src="https://github.com/user-attachments/assets/1aaddead-ecc2-4e11-b39f-0492e9a88564" />
 Fig:slew rate of folded cascode amplifier

