## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Adriel Dennis M | **Reg. No.:** |26012668|
|---|---|---|---|
| **Date:** |04/12/2026| **Batch / Section:** |26ODJ084|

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

<img width="1600" height="1200" alt="WhatsApp Image 2026-12-04 at 7 56 59 PM (2)" src="https://github.com/user-attachments/assets/53001819-5a50-41ef-9788-314313941c7a" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1200" alt="WhatsApp Image 2026-12-04 at 7 56 59 PM (1)" src="https://github.com/user-attachments/assets/14203da4-292a-48b5-9411-d98f45f993cb" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1917" height="1078" alt="Screenshot 2026-12-04 174339" src="https://github.com/user-attachments/assets/8f68b577-d2c7-4b71-8186-9ad9cce4c78e" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation


<img width="1917" height="1078" alt="Screenshot 2026-12-04 175059" src="https://github.com/user-attachments/assets/4df17dc4-8a09-4b96-9bd0-a15e218fa053" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |100|16.68|27.8|55.6|100.05|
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
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-04 at 7 56 58 PM" src="https://github.com/user-attachments/assets/20095937-1ea1-4325-a722-d5a91bfc8d44" />
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-04 at 7 56 58 PM (1)" src="https://github.com/user-attachments/assets/7835b849-f21b-4aee-b184-0b0033fedc14" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-04 at 7 56 58 PM (2)" src="https://github.com/user-attachments/assets/2d8225ea-87d7-4fbd-b651-181267437568" />
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-04 at 7 56 59 PM" src="https://github.com/user-attachments/assets/a2b4549d-1658-4295-94fc-fa979d0723df" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
