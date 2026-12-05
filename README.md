# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:Anushka | | **Reg. No.:26011367 | |
|---|---|---|---|
| **Date:25-11-2026| | **Batch / Section:2026-2027 | |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

*[ Insert the line regulation circuit diagram here ]*<img width="334" height="670" alt="{4DEABDE8-F41F-4306-9602-B7629CF8B589}" src="https://github.com/user-attachments/assets/f1bf8377-8ecc-4398-bf1b-d5cfc641c1d5" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="316" height="680" alt="{4CEB5508-CE59-4F25-995A-5B38BD4D2E91}" src="https://github.com/user-attachments/assets/e782d61d-011f-425e-b5b2-22036603ce4d" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

*[ Paste the Proteus line regulation simulation screenshot here ]*<img width="805" height="477" alt="{FD91FCFE-8B60-4DDD-9EE4-FC967AAE05C2}" src="https://github.com/user-attachments/assets/094625d4-e768-43d8-a405-226a64542148" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

*[ Paste the Proteus load regulation simulation screenshot here ]*<img width="708" height="484" alt="{E5F04B04-B980-461F-AC9E-C207446F1D48}" src="https://github.com/user-attachments/assets/4e7ea2da-8e41-400f-8e9e-5da2a95ef130" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ________ Ω, constant)

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/f4c187f3-ca21-443a-b84d-08734fd0a064" />

### B. Load regulation (Vin = ________ V, constant; VNL = ________ V)




## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

*[ Paste / draw the line regulation graph here ]*<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/28dc9fbf-1715-41a3-85f7-d5d40cb58a89" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

*[ Paste / draw the load regulation graph here ]*<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/f65745c0-efbe-4b25-aaf5-29c7199c6306" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
