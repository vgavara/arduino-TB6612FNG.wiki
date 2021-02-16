# Abstract
This document exposes the integration of the library [SAMD21_turbo_PWM](https://github.com/ocrdu/Arduino_SAMD21_turbo_PWM) into Arduino_TB6612FNG in order to support driving motors using a custom PWM frequency.

# Background
When driving DC motors with PWM, a careful frequency selection greatly improves both performance and motor life ([1](#r1)).

Though the PWM frequency on Arduinos can be customized, it requires deep knowledges on each specific Arduino hardware platform. That implies the usage of specific, hardware-dependant libraries when dealing with PWM frequency customization.

The default PWM frequency on SAMD12-based Arduinos is fixed to 732Hz, whereas the max switching frequency of Toshiba TB6612FNG driver is 100kHz. Therefore, there is a considerable difference between the generator PWM frequency and the driver absolute maximum switching value.

Based on that previously exposed, supporting PWM frequency customization at `Motor` class level is both feasible and desirable. For that purpose, specific hardware libraries exist and can be used, though the scope of this document only covers the frequency customization on SAMD21 based Arduinos by using the library [SAMD21_turbo_PWM](https://github.com/ocrdu/Arduino_SAMD21_turbo_PWM).

# Applying frequency customization
SAMD21_turbo_PWM uses the Processor Generic Clock as PWM source, what means using a base frequency of 48Mhz. As exposed in [2](#r2) and [3](#r3), this source can be connected to different different Timers/Counters for Control (TCC) that are in charge of generating the desired PWM frequency and duty cycle based on the user configuration. Specifically, the PWM frequency in kHz is defined by the formula:

![](https://bit.ly/3u6OpCH)


Where:
* _GCLK_ is the Generic Clock frequency, in kHz. Since SAMD21_turbo_PWM uses the Processor Generic Clock as source, this value is 48000.
* _N_ is the prescaler value.
* _PER_ is the PERIOD register value. Depending on specific conditions out of the scope of this document, the PER register can have a size of 16 or 24 bits.

For the specific need of customizing the frequency for driving a motor via a Toshiba TB6612FNG, _N_ can be set to 1 while _PER_ must range from 240 (PWM frequency = 100 kHz, ie, the max. TB6612FNG switching frequency) to 32768 (PWM frequency = 732 Hz, ie, the default Arduino frequency).

_PER_ value also determines the PWM duty cycle resolution based on the formula:

![](https://bit.ly/3bdX2CC)

With the above values, the PWM resolution will range from 256 at 100kHz (the default Arduino PWM resolution) to above 1024 for frequencies below 23,4kHz as shown in this table:

| Resolution | Lower Frequency  (kHz) | Higher Frequency (kHz) |
|------------|------------------------|------------------------|
| 256        | 100                    | 96,1                   |
| 512        | 95,7                   | 47                     |
| 1024       | 46,9                   | 23,5                   |
| >=2048     | 23,4                   | 0,7                    |


Specifically, SAMD21_turbo_PWM works with TCC0, TCC1 and TCC2 that for the purposes of this document determine what

# References
<a name="r1"></a>1. [Controlling Brushed DC Motors Using PWM](https://www.machinedesign.com/materials/article/21125511/controlling-brushed-dc-motors-using-pwm)
<a name="r2"></a>2. [Arduino Zero (SAMD21) Raw PWM Using CMSIS](https://shawnhymel.com/1710/arduino-zero-samd21-raw-pwm-using-cmsis/)
<a name="r3"></a>3. [Changing Arduino Zero PWM Frequency (Arduino forum)](https://forum.arduino.cc/index.php?topic=346731.0)