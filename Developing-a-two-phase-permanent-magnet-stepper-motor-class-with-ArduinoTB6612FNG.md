# Table of contents

- [Abstract](#abstract)
- [Background](#background)
- [Section](#section)
  * [Sub section](#sub-section)
- [References](#references)

# Abstract
This document exposes the integration of the library [SAMD21_turbo_PWM](https://github.com/ocrdu/Arduino_SAMD21_turbo_PWM) into Arduino_TB6612FNG in order to support driving motors using a custom PWM frequency.

# Background
When driving DC motors with PWM, a careful frequency customization greatly improves both performance and motor life ([1](#r1)). Frequencies in the range of kiloHertz, specially above the human sonic limit (20kHz) are desirable.

Though the PWM frequency on Arduinos can be customized, it requires deep knowledges on each specific Arduino hardware platform. That implies using specific, hardware-dependant libraries when dealing with PWM frequency customization.

The default PWM frequency on SAMD21-based Arduinos is fixed to 732Hz, whereas the max switching frequency of Toshiba TB6612FNG driver is 100kHz. Therefore there is an important difference (99,3kHz) between the generator PWM frequency and the driver absolute maximum switching value.

Based on that previously exposed, supporting PWM frequency customization at `Motor` class level is both feasible and desirable. For that purpose, specific hardware libraries exist and can be used, though the scope of this document only covers the frequency customization on SAMD21 based Arduinos by using the library [SAMD21_turbo_PWM](https://github.com/ocrdu/Arduino_SAMD21_turbo_PWM).

# Section
## Sub section

# References
1. <a name="r1"></a>[Tutorial: The Basics of Stepper Motors](https://www.automate.org/industry-insights/tutorial-the-basics-of-stepper-motors-part-i)