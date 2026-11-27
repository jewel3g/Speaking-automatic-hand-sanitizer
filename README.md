# Speaking-automatic-hand-sanitizer
Create a sanitizing system that run automatically and it can speak .

## Engineering context and validation

Touch-free dispenser with audio feedback concept. Verify sensing, actuator timing, liquid compatibility and electrical safety before practical use.

This repository is part of the [electronics and embedded systems portfolio](https://jewel3g.github.io). Review source files and hardware documentation for implementation details. Production readiness and compliance are not independently verified.

## Proposed embedded verification plan

Characterize proximity detection, debounce timing and actuator response. Test stuck sensors, repeated triggers, low supply voltage and safe reset behavior. Record dispensing repeatability and power consumption under defined conditions. Keep actuator drive circuitry separate from low-voltage logic where required.
