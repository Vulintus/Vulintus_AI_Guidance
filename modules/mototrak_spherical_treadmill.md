# MotoTrak Spherical Treadmill Module (MT-ST)

![MotoTrak Spherical Treadmill Module (MT-ST)](modules\images\mototrak_spherical_treadmill.png)

## Module Description

Vulintus' MotoTrak Spherical Treadmill Module (MT-ST) for mice consists of a 200mm diameter styrofoam ball floated by compressed air in a bowl-shaped base. Mice, typically headfixed to a suspended, are placed on top of the ball and allowed to run. Two optical (computer) mouse sensors mounted in the base track rotation of the ball through all three x-y-z axes, the measurements from which are translated into a virtual movement path for the mouse.

The treadmill can operate at either a standalone device, powered and communicating with a computer through a USB connection, or as module connected to Vulintus' [OmniTrak Common Controller]() through an [OmniTrak Serial Communication]() connection for coordination with other Vulintus modules for operant behavioral tasks. When connected by USB, the module can also be toggled into an Human Interface Device (HID) output mode to work with virtual reality programs suchs as [MouseGoggles](https://github.com/sn-lab/MouseGoggles).

The base of the spherical treadmill is mounted to an acrylic plate that can be customized for attachment to other equipment, such as a head-fixing stereotaxic frame or an optical breadboard.

The spherical treadmill requires a compressed air supply to operate. If your laboratory building has a compressed air system, that will likely be more than sufficient, but the connection will likely need a valve to control airflow. If your building compressed air system outlets don't have inline valves, Vulintus can recommend an inexpensive setup based on your regional connection standards. If your lab needs to provide its own compressed air supply, you can purchase a relatively quiet air compressor in a soundproof cabinet. Vulintus recommends the [California Air Tools 8010SPC](https://californiaairtools.com/product/california-air-tools-8010spc-ultra-quiet-1-0-hp-oil-free-10-gallon-air-compressor-in-sound-proof-cabinet/), which is also available on [Amazon](https://www.amazon.com/California-Air-Tools-8010SPC-Compressor/dp/B00GHPO8I2/). Vulintus will assemble your spherical treadmill with a compressed air connector appropriate for your compressed air system.

---

## Variants

Currently, Vulintus' spherical treadmill is only available for mice, but we're working on a larger version for use with rats.

---

## Programming

To program the module in the Arduino IDE, install the [Vulintus Board Definitions](https://github.com/Vulintus/Vulintus_Board_Definitions) and select "MotoTrak Spherical Treadmill (MT-st)" from "Vulintus SAMD Devices" as the target board. Then, in the Tools menu, set the "Ball Diameter" to "200mm" (it is currently the only option) and set the "Circuit Board Version" to "Version 0.2" (it will also  be the only option). The pin definitions below refer to this board definition.
