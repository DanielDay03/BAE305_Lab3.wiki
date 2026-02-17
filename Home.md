# For Good Measure: Basic Circuits
Group Members: Daniel Day and Grace Benton <br>
February 16, 2026
## Introduction:
   The point of this laboratory exercise was to test our ability and get hands on experience with circuit analysis. There are three main ways to simplify circuits Thevenin, Norton, and Superposition Theorem. Once the circuits had been simplified we were able to analyze them using, Kirchhoff's
voltage law (KVL), Kirchhoff's current law (KCL), and Ohm’s law. In this lab we were also able to practice soldering on the circuit we built before taking measurements. We took additional measurements on a circuit built on a bread board.
## Methods:
### Part 1-Series Circuit
1. To verify that all resistors were within their tolerance, we measured the resistance of each with the DMM and recorded them in Table 1.1.
2. Following the series circuit schematic shown in Figure 1 below, we built the circuit on the protoboard with resistors of the following values: R1=1K, R2=2.2K, R3=5.1K, shown in Figure 2.<br>

![Figure1_Lab3_BAE305](https://github.com/user-attachments/assets/b331b831-1cec-4981-ab33-9a51348284a7)
<br>Figure 1: Series Circuit<br><br><br>

![Figure2_Lab3_BAE305](https://github.com/user-attachments/assets/b4fa9c60-4239-4137-a6fe-f93c5e9e6f6b)
<br>Figure 2: The series circuit on the solder board.<br><br>
3. Before we started to solder, first we put on safety glasses, then we cleaned off the soldering iron using the brass sponge and heated the iron to 553 degrees.
4. To solder the circuit on the board, we first held the iron to the joint of the wire and the board, then touched the solder to the joint until enough solder melted to form the joint. The final circuit is shown in Figure 3. 
![Figure3_Lab3_BAE305](https://github.com/user-attachments/assets/8bd8b01d-5c86-4f02-b05e-1ac3ec735278)
<br>Figure 3: Completed and soldered series circuit.<br><br><br>
5. After all the Soldering was completed, we turned off the iron and removed the safety glasses. 
6. With the Voltage supply set to 10V, we connected it to the circuit at the end of R1 and R3.
7. We then measured the voltage drop across each resistor and recorded those values in Table 1.2, shown in Figure 4.
![Figure4_Lab3_BAE305](https://github.com/user-attachments/assets/c9210335-c9cc-4e54-a198-ecbf9942bbbc)
<br>Figure 4: DMM leads connected to circuit to measure voltage drop across a resistor.<br><br>

### Part 2.1-Parallel Circuit-KCL
1. Before building the part 2.1 circuit, we confirmed that the following resistors, R1 = 4.7 kΩ R2 = 6.8 kΩ R3 = 15 kΩ R4 = 220 kΩ R5=RL = 2.2 kΩ, were within tolerance and recorded their values in Table 1.1. 
2. To confirm the output voltage from the power supply, we connected the DMM's leads to the DC Power Supply's leads to confirm the voltage was within 0.1V of 12.0V.
3. Following the schematic shown in Figure 5 below, we built the circuit on the prototyping breadboard and connected the voltage source to the breadboard.
![Figure5_Lab3_BAE305](https://github.com/user-attachments/assets/041573f8-de07-4ffb-ae86-3ad60d54a322)
<br>Figure 5: Diagram of the parallel circuit.<br><br><br>
4. Before measuring the current through all the resistors, we changed our red DMM lead from the voltage to the mA port, moved the dial to have the DMM read mA, and changed the DMM to read DC. To measure the current through R1 we connected the Red DMM lead to the Red Power supply lead and the Black DMM lead to the start of R1. This interrupted the circuit at R1, and completed the circuit with the DMM, in order to measure the current through R1. 
5. To measure across R2 and R3, we interrupted the circuit between R2 and R3 by connecting the red DMM lead to the output of R2 and connected the black lead to the input of R3, inserting the DMM in series with R2 and R3, as shown in Figure 6 below. To measure the current across R4, we connected the red lead to the output of R4 and the black lead to the ground node.
![Figure6_Lab3_BAE305](https://github.com/user-attachments/assets/ca502a7b-cd57-4330-bd11-cd0b51a979a9)
<br>Figure 6: Image of the DMM in series with R2 and R3.<br><br><br>
6. To measure the current across R5, we did not move the black lead but connected the red lead to the output of R5. All the measured current values are recorded in Table 2.1.

### Part 2.2-Parallel Circuit-KVL
1. Before measuring the voltage drops, we moved the red lead back to the voltage port and changed the DMM settings to measure voltage.
2. To measure the voltage drop across the resistors, we completed the same steps as part 1 and repeated them for each resistor and recorded the values in Table 2.2
3. To calculate the voltage drop across each resistor, we first found the equivalent resistance of the parallel resistors by using the following equation 1 / Rparallel = (1/R23) + (1/R4) + (1/R5). Then calculated the total resistance of the circuit using the equation Rtotal = R1 + Rparallel to be used in Ohm's law to calculate Itotal = V / Rtotal. Using the calculated Rtotal, Rparallel, Itotal, given induvial resistance, and found currents, in Table 2.1, we calulated the voltage drop for each induvial resistor and record the values in Table 2.2.

### Part 2.3-Parallel Circuit-Thevenin and Norton
1. Before using the Thevenin Theorem we remove R5 from the Circuit built in Part 2.1. It is worth noting, that the current I3 that was being split between R4 and R5 is now going through only R4
2. We measured the voltage across R4 which is the voltage that would be applied to the "Load" and also is Vth. These values are recorded in Table 2.3
3. Using the DMM in DC current mode, we short circuit R4 to measure the current at the load terminals. This measures In, which we recorded in <br> Table 2.3.
4. Next, we removed the power supply and replaced it with a single wire connecting R1 to R3 and R4.
5. We then measured (Rth/Rn) for the whole circuit, by measuring the current through the circuit from R1 to the wire connecting to R3 and R4.
## Results:
<caption> Table 1.1 </caption>

Resistor (k&ohm;) | Measured (k&ohm;)| Tolerance | In Tolerance (Yes/No)
-- | -- | -- | --
1 | 0.979 | +-0.05 | Yes
2.2 | 2.161 | +-0.05 | Yes
2.2 | 2.16 | +-0.05 | Yes
5.1 | 4.993 | +-0.05 | Yes
4.7 | 4.715 | +-0.05 | Yes
6.8 | 7.26 | +-0.1 | Yes
15 | 14.72 | +-0.05 | Yes
220 | 229.1 | +-0.1 | Yes |

<caption> Table 1.2 </caption>

Series Circuit|  
-- | --
Resistor (k&ohm;) | Voltage Drop (V)
1K | -1.203
2.2k | -2.654
5.1 | -6.131

<caption> Table 1.3 </caption>

| Series Circuit | Current (A)    |
-- | --
| Calculated   | 0.001205       |
| Measured     | 0.001230       |

<caption> Table 2.1 </caption>

current | measured (mA)
-- | --
i1 | 1.81
i2,3 | 0.17
i2 | 0.02
i5,iL | 1.64

<caption> Table 2.2 </caption>

Voltage (V) | measured | calculated
-- | -- | --
V1 | 8.51 | 8.507
V2 | 3.519 | 3.706
V3 | 3.519 | 4.4
V4 | 3.519 | 3.608




<caption> Table 2.3 </caption>

Variable | Measured | Calculated
-- | -- | --
Vth(V) | 9.74 | 9.701203
Inorton (mA) | 2.54 | 2.553191
Rth/Rnorton (kohms) | 24.78 | 24.53457





## Discussion:
<mark>Something to discuss would be table 2.2 and how the values of measured and calculated do not align for V3. I think it is because i2 in table 2.1 was measured a little bit high.</mark>
## Conclusion: