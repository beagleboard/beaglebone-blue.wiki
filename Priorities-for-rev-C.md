# Priorities
* Update to dual-A53 processor
* Protect serial ports and others that could drive inputs while power is off
* Switch USB type-microB to USB type-C
* Add 5Gbps (SS) to USB type-C
* Add mux to support USB type-C host mode (cable flip support)
* Perform PD on USB type-C to enable charging when 20V is available, drop barrel jack
* [Move MPU9250 to SPI](https://github.com/beagleboard/beaglebone-blue/issues/43)
* Swap out motor connectors
* Move up to 3S LiPo battery and 12V motors
* Add support for quad 3-phase motors
* Add BeagleConnect-compatible subG wireless
* Add Pi-compatible CSI connector for camera
* Add 5GHz WiFi
* Add PCIe as alt-mode to USB type-C
* Add RS-485

# Features suitable to remove
* Bluetooth (not commonly used, whereas BLE and SubG can be more useful)
* 2.4GHz WiFi (too much interference)

# Example motors to drive

## Brushed DC

## 3 phase (BLDC, 3 phase stepper, etc.)
* https://www.moonsindustries.com/series/nema-17-smooth-hybrid-stepper-motors-b020302

# Issues to review
* https://github.com/beagleboard/beaglebone-blue/issues?q=is%3Aissue+is%3Aopen+label%3Afix-in-rev-b
* https://github.com/beagleboard/beaglebone-blue/issues?q=is%3Aissue+is%3Aopen+label%3Afix-in-rev-c

# Integrate feedback from
* TAMU - https://mxet.github.io/SCUTTLE/ - https://docs.google.com/document/d/1LxO_4hpFQ1i4Vw9NmBai6ByAXrzt0i4g4wozqWoz0x4/edit?usp=sharing
* GT - https://fis.gatech.edu/multisensor-kit-mechanical-assembly/
