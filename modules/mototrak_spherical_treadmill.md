# MotoTrak Spherical Treadmill Module (MT-ST)

![MotoTrak Spherical Treadmill Module (MT-ST)](images/mototrak_spherical_treadmill.png)

## Module Description

Vulintus' MotoTrak Spherical Treadmill Module (MT-ST) for mice consists of a 200mm diameter styrofoam ball floated by compressed air in a bowl-shaped base. Mice, typically headfixed, are placed on top of the ball and allowed to run while the ball passively rotates below them counter to their intended movement. Two optical (computer) mouse sensors mounted in the base track rotation of the ball through all three x-y-z axes, the measurements from which are translated into a virtual movement path for the mouse.

The treadmill can operate as either a standalone device, powered and communicating with a computer through a USB connection, or as module connected to Vulintus' [OmniTrak Common Controller](controllers/omnitrak_common_controller.md) through an [OmniTrak Serial Communication]() connection for coordination with other Vulintus modules for operant behavioral tasks, such as our [Treadmill Walking Task](https://github.com/Vulintus/MotoTrak_Treadmill_Walking_Task). When connected by USB, the module can also be toggled into an Human Interface Device (HID) output mode to work with virtual reality programs suchs as [MouseGoggles](https://github.com/sn-lab/MouseGoggles).

The base of the spherical treadmill is mounted to an acrylic plate that can be customized for attachment to other equipment, such as a head-fixing stereotaxic frame or an optical breadboard.

The spherical treadmill requires a compressed air supply to operate. If your laboratory building has a compressed air system, that will likely be more than sufficient, but the connection will likely need a valve to control airflow. If your building compressed air system outlets don't have inline valves, Vulintus can recommend an inexpensive setup based on your regional connection standards. If your lab needs to provide its own compressed air supply, you can purchase a relatively quiet air compressor in a soundproof cabinet. Vulintus recommends the [California Air Tools 8010SPC](https://californiaairtools.com/product/california-air-tools-8010spc-ultra-quiet-1-0-hp-oil-free-10-gallon-air-compressor-in-sound-proof-cabinet/), which is also available on [Amazon](https://www.amazon.com/California-Air-Tools-8010SPC-Compressor/dp/B00GHPO8I2/). Vulintus will assemble your spherical treadmill with a compressed air connector appropriate for your compressed air system.

---

## Variants

Currently, Vulintus' spherical treadmill is only available for mice, but we're working on a larger version for use with rats.

---

## Programming

To program the module in the Arduino IDE, install the [Vulintus Board Definitions](https://github.com/Vulintus/Vulintus_Board_Definitions) and select "MotoTrak Spherical Treadmill (MT-st)" from "Vulintus SAMD Devices" as the target board. Then, in the Tools menu, set the "Ball Diameter" to "200mm" (it is currently the only option) and set the "Circuit Board Version" to "Version 0.1" (it will also be the only option).

---

## Components

The MotoTrak Spherical Treadmill Module was designed around the Microchip SAMD21E18 microcontroller so that customers can easily reprogram it using the Arduino IDE using open-source drivers and utilities. The SAMD21 is connected to the module's integrated USB-C jack, so that the module can be connected to a computer for serial-over-USB communication or programming. The USB connection also powers the module when it is not powered by an [OmniTrak Common Controller](controllers/omnitrak_common_controller.md) through its [OmniTrak Serial Communication]() (OTSC) RJ45 connection.

Ball rotation is tracked with a pair of Pixart PMW3389 optical (computer) mouse sensors set into the bowl base. Two sensors are used so that treadmill can track rotation when the axis of rotation aligns with either sensor. The PMW3389 sensors communicate with the SAMD21 through the primary Serial Peripheral Interface (SPI) bus and each sensor has connections for chip selection (PIN_PMW_CS_1 and PIN_PMW_CS_2) and for signaling motion interrupts (PIN_PMW_MOT_1 and PIN_PMW_MOT_2). A common reset connection (PIN_PMW_RST) can reset both sensors.

A basic user interface is built into the front of the bowl base, consisting of a SSD1306-based 128x32 pixel OLED display, an RGB indicator LED, a piezo buzzer for audio feedback, and a single pushbutton for mode selection. The OLED display is controlled by the SAMD21 through the primary Inter-Integrated Circuit (I2C) bus and through a dedicated reset connection (PIN_OLED_RST). The RGB indicator LED is controlled by the SAMD21 through 3 PWM-capable channels (PIN_LED_R, PIN_LED_G, and PIN_LED_B). The piezo buzzer is driven a single GPIO (PIN_SPKR) on the SAMD21, running through a PAM8904E Piezo Driver, the volume of which can be set through two enable channels (PIN_PAM_EN1 and PIN_PAM_EN2). The mode selection pushbutton (PIN_BTN) is active-low. Below the mode selection pushbutton is a reset button, accessible with a narrow rod or pin through a small hole, which directly connects to the reset pin on the SAMD21.

For connection to an [OmniTrak Common Controller](controllers/omnitrak_common_controller.md), to integrate it with other Vulintus modules and peripherals, the treadmill module has an RJ45 (i.e. ethernet-style) jack on the interface panel to support serial communication over RS-422 using Vulintus' [OTSC]() protocol. The OTSC connects to SERCOM3 (Serial1) on the SAMD21.
