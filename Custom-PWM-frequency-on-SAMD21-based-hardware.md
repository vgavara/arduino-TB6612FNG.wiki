# Abstract
This document exposes the integration of the library [SAMD21_turbo_PWM](https://github.com/ocrdu/Arduino_SAMD21_turbo_PWM) into Arduino_TB6612FNG in order to support driving motors using a custom PWM frequency.

# Background
When driving DC motors with PWM, a careful frequency selection greatly improves both performance and motor life ([1](#r1)). 

Though the PWM frequency on Arduinos can be customized, it requires deep knowledges on each specific Arduino hardware platform. That implies the usage of specific, hardware-dependant libraries when dealing with PWM frequency customization.

The default PWM frequency on SAMD12-based Arduinos is fixed to 738Hz, whereas the max switching frequency of Toshiba TB6612FNG driver is 100kHz. Therefore, there is a considerable difference between the generator PWM frequency and the driver absolute maximum switching value.

Based on that previously exposed, supporting PWM frequency customization at `Motor` class level is both feasible and desirable. For that purpose, specific hardware libraries exist and can be used, though the scope of this document only covers the frequency customization on SAMD21 based Arduinos by using the library [SAMD21_turbo_PWM](https://github.com/ocrdu/Arduino_SAMD21_turbo_PWM).

# Applying frequency customization
... in progress.

# References
<a name="r1"></a>1. [Controlling Brushed DC Motors Using PWM](https://www.machinedesign.com/materials/article/21125511/controlling-brushed-dc-motors-using-pwm)