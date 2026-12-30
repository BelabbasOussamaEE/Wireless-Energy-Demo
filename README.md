# Wireless-Energy-Demo
Transfer 100W of wireless power to light a 220V 100W lightbulb using the ZVS Mazzilli driver.

In this repo, we document how we built the wireless power transfer demonstration: the ZVS driver, the transmitter and receiver coils, the step-up ferrite transformer, and the final test.

Here are photos of the project:

<img width="2560" height="1920" alt="photo_6_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/32fb056b-e881-4d0a-b4b2-1fb624ad2b48" />

A demonstration is shown here: https://youtu.be/qqPsEMmhQsM


1- Working Principle:

The ZVS Mazzilli driver is a self-oscillating circuit that converts a DC supply into a high frequency AC current in a resonant tank, formed by a coil and a capacitor. Its two MOSFETs switch when the voltage across them is close to zero, which reduces switching losses.

The alternating current in the transmitter coil creates an alternating magnetic field. Part of this field passes through the receiver coil and induces a voltage in it (inductive coupling), which is used to power the lightbulb without any wire between the two coils.


2- Power Supply and ZVS Driver:

- Input supply: [voltage, current, source]
- MOSFETs: [part number]
- Resonant capacitor: [value and voltage rating]
- Choke: [inductance or number of turns]

<img width="2560" height="1920" alt="photo_2026-12-30_04-17-43" src="https://github.com/user-attachments/assets/ce03b479-beca-4d74-b78f-38a2a8e071d1" />


3- Step-up Ferrite Transformer:

A ferrite transformer is used to step up the voltage. [Where it sits in the circuit and why]

- Core: [type and size]
- Primary / secondary turns: [numbers]

<img width="2560" height="1920" alt="photo_2026-12-30_04-17-38" src="https://github.com/user-attachments/assets/b6313bac-0f11-4efb-8d22-7428a4dd8ce7" />


4- Transmitter and Receiver Coils:

- Transmitter: [diameter, number of turns, wire size]
- Receiver: [diameter, number of turns, wire size]
- Receiver capacitor, if used: [value]

<img width="2560" height="1920" alt="photo_2026-12-30_04-17-33" src="https://github.com/user-attachments/assets/e2e2a245-cad9-462b-b95a-ea7dd98178fd" />


5- Results:

- Operating frequency: [measured value]
- Distance between the coils: [value]
- Input power (V x I on the DC side): [value]
- Output power at the bulb: [value and how it was measured]
- Efficiency: [output / input]


6- Challenges:

[What went wrong and how it was solved]


Safety:

This circuit produces high voltages and high currents at high frequency. Do not touch the circuit while it is powered, discharge capacitors before handling them, and keep metal objects away from the coils because they can heat up.

/////////////////////////////////////

Collaborators: Special thanks to everyone who contributed to this project.

Adem:

- Soldering the step-up ferrite transformer.
- Winding the transmitter and receiver coils.
