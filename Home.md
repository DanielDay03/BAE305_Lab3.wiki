# For Good Measure: Basic Circuits
Group Members: Daniel Day and Grace Benton <br>
February 16, 2026
## Introduction:
   This laboratory exercise focused on analyzing basic electrical circuits using Kirchhoff’s Voltage Law (KVL), Kirchhoff’s Current Law (KCL), Ohm’s Law, and the Thevenin and Norton Theorems and Superposition Theorem. The purpose of this lab was to connect theoretical circuit analysis methods with physical measurements by constructing and testing both a soldered series circuit and a breadboard-based parallel circuit. In Part 1, a simple series circuit was soldered to a protoboard and analyzed by measuring voltage drops. In Part 2, a series-parallel circuit was constructed on a prototyping breadboard to verify KCL and KVL through analyzing calculated versus measured current and voltage measurements. The circuit was then reduced using Thevenin and Norton equivalent techniques, and measured values were compared to calculated theoretical values to analyze the circuit. Overall, measured results closely matched calculated values, confirming the validity of the circuit laws and network theorems. 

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
5. After all the soldering was completed, we turned off the iron and removed the safety glasses. 
6. With the Voltage supply set to 10V, we connected it to the circuit at the end of R1 and R3.
7. We then measured the voltage drop across each resistor and recorded those values in Table 1.2, shown in Figure 4.
![Figure4_Lab3_BAE305](https://github.com/user-attachments/assets/c9210335-c9cc-4e54-a198-ecbf9942bbbc)
<br>Figure 4: DMM leads connected to the circuit to measure voltage drop across a resistor.<br><br>

### Part 2.1-Parallel Circuit-KCL
1. Before building the part 2.1 circuit, we confirmed that the following resistors, R1 = 4.7 kΩ R2 = 6.8 kΩ R3 = 15 kΩ R4 = 220 kΩ R5=RL = 2.2 kΩ, were within tolerance and recorded their values in Table 1.1. 
2. To confirm the output voltage from the power supply, we connected the DMM's leads to the DC Power Supply's leads to confirm the voltage was within 0.1V of 12.0V.
3. Following the schematic shown in Figure 5 below, we built the circuit on the prototyping breadboard and connected the voltage source to the breadboard.
![Figure5_Lab3_BAE305](https://github.com/user-attachments/assets/041573f8-de07-4ffb-ae86-3ad60d54a322)
<br>Figure 5: Diagram of the parallel circuit.<br><br><br>
4. Before measuring the current through all the resistors, we changed our red DMM lead from the voltage to the mA port, moved the dial to have the DMM read mA, and changed the DMM to read DC. To measure the current through R1 we connected the Red DMM lead to the Red Power supply lead and the Black DMM lead to the start of R1. This interrupted the circuit at R1 and completed the circuit with the DMM to measure the current through R1. 
5. To measure across R2 and R3, we interrupted the circuit between R2 and R3 by connecting the red DMM lead to the output of R2 and connecting the black lead to the input of R3, inserting the DMM in series with R2 and R3, as shown in Figure 6 below. To measure the current across R4, we connected the red lead to the output of R4 and the black lead to the ground node.
![Figure6_Lab3_BAE305](https://github.com/user-attachments/assets/ca502a7b-cd57-4330-bd11-cd0b51a979a9)
<br>Figure 6: Image of the DMM in series with R2 and R3.<br><br>
6. To measure the current across R5, we did not move the black lead but connected the red lead to the output of R5. All the measured current values are recorded in Table 2.1.

### Part 2.2-Parallel Circuit-KVL
1. Before measuring the voltage drops, we moved the red lead back to the voltage port and changed the DMM settings to measure voltage.
2. To measure the voltage drop across the resistors, we completed the same steps as part 1 and repeated them for each resistor and recorded the values in Table 2.2
3. To calculate the voltage drop across each resistor, we first found the equivalent resistance of the parallel resistors by using the following equation: 1/Rparallel = (1/R23) + (1/R4) + (1/R5). Then calculated the total resistance of the circuit using the equation Rtotal = R1 + Rparallel to be used in Ohm's law to calculate Itotal = V/Rtotal. Using the calculated Rtotal, Rparallel, Itotal, given individual resistance, and found currents, in Table 2.1, we calculated the voltage drop for each resistor and recorded the values in Table 2.2.

### Part 2.3-Parallel Circuit-Thevenin and Norton
1. Before using the Thevenin Theorem, R5 was removed from the Circuit built in Part 2.1 to expose the load terminals. This allowed the remaining circuit to be analyzed as a source network.
2. To measure the Thevenin equivalent voltage (Vth), the DC power supply was reconnected and set to 12 V. Using the DMM in DC voltage mode, the voltage across the open load terminals (where R5 had been connected) was measured. This open-circuit voltage is equal to Vth. The measured value was recorded in Table 2.3.
3. To measure the Inorton current, step 4 from part 2.1 was repeated to switch the DMM settings to measure current, and connected directly across the R4, effectively short-circuiting R4. The measured current was recorded as Inorton in <br> Table 2.3.
4. Next, we removed the power supply and replaced it with a single wire connecting R1 to R3 and R4, removing all independent sources.
5. To determine the Thevenin/Norton equivalent resistance (Rth/Rn), by measuring the current through the circuit from R1 to the wire connecting to R3 and R4, as shown in Figure 7. The measured resistance represents the equivalent resistance seen by the load; this value was recorded in Table 2.3.
![Figure7_Lab3_BAE305](https://github.com/user-attachments/assets/b09bf4dc-aa25-412b-ac01-c8e10ab23879)
<br>Figure 7: Parallel Circuit with R5 removed.<br><br>
6. The measured values of Vth, Inorton, and Rth were then compared with theoretical values calculated using circuit analysis techniques.

## Results:

In Part 1, the resistance of each component was first measured using the DMM to confirm that all resistors were within their stated tolerance. These measured values are shown in Table 1.1. All resistors were confirmed to be within acceptable tolerance limits prior to circuit construction. After constructing and soldering the series circuit, the DC power supply was set to 10 V and connected across the circuit. Voltage drops across R1, R2, and R3 were measured using the DMM in voltage mode and are shown in Table 1.2. The total circuit current was then measured by placing the DMM in series with the circuit, and the measured and calculated values are compared in Table 1.3. The measured current closely matched the calculated value using Ohm’s Law.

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

In Part 2.1, the parallel circuit was built on a breadboard and powered with 12 V. The DMM was placed in series with each resistor branch to measure current. The measured currents I1, I2/3, I4, and I5/IL are recorded in Table 2.1. These values were used to verify Kirchhoff’s Current Law.

<caption> Table 2.1 </caption>

current | measured (mA)
-- | --
i1 | 1.81
i2,3 | 0.17
i4 | 0.02
i5,iL | 1.64

In Part 2.2, the DMM was switched to voltage mode and the voltage across each resistor was measured without interrupting the circuit. Measured and calculated voltage drops are shown in Table 2.2. The calculated values were obtained using Ohm’s Law and the previously recorded branch currents.

<caption> Table 2.2 </caption>

Voltage (V) | measured | calculated
-- | -- | --
V1 | 8.51 | 8.507
V2 | 3.519 | 3.706
V3 | 3.519 | 4.4
V4 | 3.519 | 3.608

In Part 2.3, R5 was removed to analyze the circuit using Thevenin and Norton equivalent methods. The open-circuit voltage across the load terminals was measured to obtain Vth. The short-circuit current was measured to obtain Inorton. The equivalent resistance was then measured with the power supply removed. Measured and calculated Thevenin and Norton values are summarized in Table 2.3. The experimental values were in close agreement with theoretical predictions.

<caption> Table 2.3 </caption>

Variable | Measured | Calculated
-- | -- | --
Vth(V) | 9.74 | 9.701203
Inorton (mA) | 2.54 | 2.553191
Rth/Rnorton (kΩ) | 24.78 | 24.53457


## Discussion:

Discussion Question 1: Are the measured currents in agreement with Kirchhoff’s Current Law? Kirchhoff’s Current Law states that the algebraic sum of the currents entering and leaving a node must equal zero. In this circuit, the total current entering the node after R1 should equal the sum of the branch currents through R2/R3, R4, and R5. From Table 2.1: I1 = 1.81 mA, I2/3 = 0.17 mA, I5 = 1.64 mA. Adding the branch currents: 0.17 mA + 0.02mA + 1.64 mA = 1.83 mA. This approximately is equal to the measured value of I1. Therefore, the measured currents satisfy Kirchhoff’s Current Law within experimental error. This confirms that current entering the node equals the current leaving the node.

Discussion Question 2: Compare the measured values and the calculated values. Are these in agreement with Kirchhoff’s Voltage Law? Kirchhoff’s Voltage Law states that the algebraic sum of voltages around a closed loop must equal zero. In the parallel portion of the circuit, the voltage across each branch should be the same. From Table 2.2, the measured voltages across R2, R3, and R4 are all approximately 3.519 V. This confirms that the parallel branches share the same voltage, which is consistent with circuit theory. There is a noticeable difference between the measured and calculated values for V3. The calculated value for V3 was higher than the measured value. This discrepancy is likely due to a small measurement error in I4 from Table 2.1. Since voltage was calculated using Ohm’s Law (V = IR), any small error in current measurement would significantly affect the calculated voltage. Despite this small difference, the measured voltages satisfy KVL because the voltage drop across R1 plus the voltage across the parallel network equals approximately the source voltage of 12 V. Therefore, the measured values are in agreement with Kirchhoff’s Voltage Law within reasonable experimental error.

Discussion Question 3: Calculate the power delivered by the power supply and the power dissipated by every resistor. Is the power delivered by the power supply equal to the total power dissipated? Power delivered by the source is calculated using: Psource = V × I1. Using measured values: Psource = 12 V × 0.00181≈ 0.02172 W. Power dissipated in each resistor is calculated using: P = I²R For R1: P1 = (0.00181)² × 4700 ≈ 0.0154 W. For the R2/R3 branch (using I2/3 = 0.00017 A): P2 = (0.00017)² × 6800 ≈ 0.00020 W, P3 = (0.00017)² × 15000 ≈ 0.00043 W. For R5, using I5 = 0.00164 A: P5 = (0.00164)² × 2200 ≈0.0059W. For R4: P4 because R4 carries a very small current, its power dissipation is negligible. Adding all dissipated powers gives approximately 0.0217 W, which closely matches the power delivered by the source. Therefore, the power delivered by the power supply is approximately equal to the total power dissipated by the resistors. This confirms conservation of energy in the circuit. 

Discussion Question 4: Using circuit analysis, calculate RTH, IN, and VTH, and compare them with the measured values. Are the calculated values in agreement with the measured values? From Table 2.3: Measured VTH = 9.74 V, Calculated VTH = 9.701 V, Measured IN = 2.54 mA, Calculated IN = 2.553 mA, 
Measured RTH = 24.78 kΩ, Calculated RTH = 24.535 kΩ. The measured and calculated values are very close to each other, with only minor differences due to resistor tolerances and measurement limitations of the DMM. The small variation falls well within acceptable experimental error. This confirms that Thevenin’s and Norton’s theorems accurately model the behavior of the original circuit. The experimental measurements validate the theoretical circuit analysis.

## Conclusion:
   In this laboratory exercise, we applied Kirchhoff’s Voltage Law, Kirchhoff’s Current Law, Ohm’s Law, and Thevenin’s and Norton’s theorems to analyze both series and parallel circuits. We gained practical experience building circuits on a solder board and a prototyping breadboard, as well as measuring voltage and current using a digital multimeter. The measured data closely matched the calculated theoretical values. Kirchhoff’s Current Law was verified by showing that the total current entering a node equaled the sum of the branch currents. Kirchhoff’s Voltage Law was verified by confirming that voltage drops around closed loops equaled the source voltage. Additionally, the Thevenin and Norton equivalent values measured experimentally closely matched the calculated values, confirming the validity of these theorems. Overall, this lab reinforced the relationship between theoretical circuit analysis and real-world electrical measurements, while also strengthening our practical skills in soldering, circuit construction, and instrumentation use.