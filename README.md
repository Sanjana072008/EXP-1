## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Sanjana R D | **Reg. No.:** | 26003854 |
|---|---|---|---|
| **Date:** |04/12/2026 | **Batch / Section:** |26ODJ121 |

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

<img width="1280" height="891" alt="image" src="https://github.com/user-attachments/assets/9a2004c9-ebb9-4410-b63a-28c0ab280659" />



### B. KCL circuit diagram

<img width="1280" height="916" alt="image" src="https://github.com/user-attachments/assets/3f2e0606-7979-4225-9a2c-c161b0c50065" />



## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1172" height="709" alt="Screenshot 2026-09-30 162044" src="https://github.com/user-attachments/assets/454364b0-00f9-4b5c-add7-e39a7d382a58" />




### B. KCL simulation
<img width="1920" height="1080" alt="Screenshot (13)" src="https://github.com/user-attachments/assets/256c4101-2c8f-45f8-8d3e-94b5fbb7dd0d" />



## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="1280" height="654" alt="image" src="https://github.com/user-attachments/assets/3bba89b9-b0c1-4398-982d-627615ceed11" />


### B. KCL – Current measurements
<img width="1280" height="414" alt="image" src="https://github.com/user-attachments/assets/0ccd3786-6992-4756-b2e3-4294a25d1027" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="1280" height="970" alt="image" src="https://github.com/user-attachments/assets/c0cacdf6-246d-4082-9d51-85cc40d8de65" />
<img width="1267" height="420" alt="image" src="https://github.com/user-attachments/assets/6208172b-8d15-43ec-b577-7ba65d62618e" />




**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="1249" height="1280" alt="image" src="https://github.com/user-attachments/assets/bd0041b9-3390-4763-9f0e-64b407447fec" />
<img width="1096" height="572" alt="image" src="https://github.com/user-attachments/assets/75e1ea0c-f8fa-4fcf-9546-302e08df5a37" />




**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
