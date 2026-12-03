# OmniTrak Nosepoke Module (OT-NP)

## Module Description

Vulintus' OmniTrak Nosepoke Module (OT-NP) detects nosing responses in operation behavioral tasks and can also produce basic audio and visual cues eminating from the nosepoke module. The nosepoke port diameter is customizable for different animal sizes, but is commonly made in either a 13mm diameter for mice or a 20mm for mice. The module fits into one standard [OmniTrak Module Port]() and comes in either the 70mm or 120mm height standard. The nosepoke height can be varied by either customizing the mounting height of the OmniTrak Module Port or by adjusting the height of the floor with a customizable 3D-printed riser. The nosepoke hole is recesed into the module such that the module face is flush with the rest of the cage wall. For visual cues, an RGBW LED is set into the nosepoke face 25mm above the nosepoke, measured center-to-center. For audio cues, a small electromagnetic speaker is set into the nosepoke face XXmm above the nosepoke, measured center-center. To detect approaches that might not result in a nosepoke, a capacitive sensing plane is integrated in to the nosepoke circuit board directly below the nosepoke.

---

## Variants

---

## Programming

To program the module in the Arduino IDE, install the [Vulintus Board Definitions]() and selection "OmniTrak Nosepoke Module (OT-NP)" from "Vulintus AVR Devices" as the target board. Then, in the Tools menu, set the "Circuit Board Version" to the version matching your nosepoke (most nosepokes are Version 3.1).


---

## Electronics

The OmniTrak Nosepoke Module was designed around an ATmega328 microcontroller, so that users can easily reprogram it using the Arduino IDE using Arduino's built-in drivers for the Arduino UNO. The circuit includes an FTDI FT230X USB-to-UART bridge so that the module can be directly connected to a computer through its integrated USB-C jack.