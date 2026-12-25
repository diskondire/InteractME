# Technical proof-of-concept test plan

Not executed. Use isolated demo scripts and harmless actions; never modify RydeME during this checkpoint.

| ID | Test | Pass condition |
|---|---|---|
| POC-01 | Stock wheel | Opens and renders |
| POC-02 | Hold/release | Predictable transitions |
| POC-03 | Mouse direction | Correct sector |
| POC-04 | Controller direction | Correct sector |
| POC-05 | Input suppression | No unintended gameplay input |
| POC-06 | 1,000 cycles | Zero duplicate actions, no persistent UI/registrations |
| POC-07 | Cross-script request | Correct result |
| POC-08 | State event | Correct synchronization |
| POC-09 | Missing provider | Other actions remain usable |
| POC-10 | Reload while active | UI and controls recover |
| POC-11 | Provider failure | Isolated error |
| POC-12 | Baseline/idle/active profiling | Measured costs and frame-time comparison |
| POC-13 | Native menu/phone conflict | No conflicting focus |
| POC-14 | Driving/on foot | Correct focus and cleanup |
| POC-15 | Resolution change | Correct positioning |

Offline: registry, dispatcher, state transitions, error cases, config, contracts. Live: actual rendering, inputs, game control suppression, reload, frame-time and runtime calls. Record game/framework version, configuration, logs and observed result for each. Rollback: remove/disable only the isolated demo mod, restore focus and leave framework and RydeME data intact.
