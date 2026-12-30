# Wireless-Energy-Demo
Transfer wireless power to light a 220V 100W lightbulb using the ZVS Mazzilli driver.

In this project we only document the construction of the transmitter and receiver coils , as the driver part is covered in the ZVS-DRSST repo.

Here is a photo of the completed build :

<img width="2560" height="1920" alt="photo_6_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/32fb056b-e881-4d0a-b4b2-1fb624ad2b48" />

A demonstration is shown here: https://youtu.be/qqPsEMmhQsM


1- Working Principle:

The ZVS Mazzilli driver is a self-oscillating circuit that converts a DC supply into a high frequency AC current in a resonant tank, formed by a coil and a capacitor. Its two MOSFETs switch when the voltage across them is close to zero, which reduces switching losses.

The alternating current in the transmitter coil creates an alternating magnetic field. Part of this field passes through the receiver coil and induces a voltage in it (electromagnetic induction), which is used to power the lightbulb without any wire between the two coils.

The most important part is the proper tuning of the transmitter and receiver coils , by constructing two geometrically identical coils and using the same resonant capacitor value (1uF) we obtain a tuned pair of oscillators both having the same natural frequency omega_0, this detail is what insures efficient energy transfer into the load.

<img width="2560" height="1920" alt="photo_2026-12-30_04-17-43" src="https://github.com/user-attachments/assets/ce03b479-beca-4d74-b78f-38a2a8e071d1" />


3- Step-up Ferrite Transformer:

A ferrite transformer extracted from a 220V to 19V laptop charger is used to step up the voltage across the receiver LC tank to about 105V when the coils are very close to each other, if not used , the 220V light bulb will not light up.

<img width="2560" height="1920" alt="photo_2026-12-30_04-17-38" src="https://github.com/user-attachments/assets/b6313bac-0f11-4efb-8d22-7428a4dd8ce7" />


4- Transmitter and Receiver Coils:

both the transmitter and receiver coils are made from 4 turns of 2.5mm insulated copper wire , with a plastic former , that is cut from an old enameled copper wire spool.

<img width="2560" height="1920" alt="photo_2026-12-30_04-17-33" src="https://github.com/user-attachments/assets/e2e2a245-cad9-462b-b95a-ea7dd98178fd" />

Disclaimer : this is by no means a tutorial, a video form explanation of the physics involved and the methods used to simulate such a system , and those used to gauge the performance of this particular system (efficency) may or may not  be posted in the future.

Collaborators: 

Adem:

- Soldering the step-up ferrite transformer.
- Winding the transmitter and receiver coils.
