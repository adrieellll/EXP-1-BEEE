## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Adriel Dennis M | **Reg. No.:** |26012668|
|---|---|---|---|
| **Date:** |28/11/2026| **Batch / Section:** |26ODJ084|

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1252" height="1600" alt="KVL circuit" src="https://github.com/user-attachments/assets/81cf3d34-54bb-41c8-bd89-a247f0cca8f9" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1273" height="1600" alt="KCL circuit" src="https://github.com/user-attachments/assets/100c2d5d-954b-42dc-b4e1-cd8cf4430781" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d4d4572d-d61e-4e19-863c-d1e53dcdafb4" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bffb4121-0b51-44f8-9398-8d335e9d07e0" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |100|1668|27.8|55.6|100.05|
| Practical |100|16.7|27.8|55.6|100.1|

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |-1.48|1.85|0.56|52.63| | |
| Practical |1.58|1.05|0.53|52.6| | |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1178" alt="kvl cal 1" src="https://github.com/user-attachments/assets/b4a106b1-820a-40e0-aa0a-c703a857f5aa" />
<img width="1296" height="310" alt="kvl cal 2" src="https://github.com/user-attachments/assets/17f8abeb-c5fd-4c25-9a68-57c5b60b17f4" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1296" height="1168" alt="kcl cal 1" src="https://github.com/user-attachments/assets/859d33db-111e-4ff5-84da-e131d3681f93" />
<img width="1600" height="1124" alt="kcl cal 2" src="https://github.com/user-attachments/assets/c5720eef-e6f8-4493-86ee-0b4718863ca1" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
