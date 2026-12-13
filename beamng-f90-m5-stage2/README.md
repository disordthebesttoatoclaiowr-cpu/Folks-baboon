# F90 M5 Stage 2 Sound Mod for BeamNG.drive

This folder is the project workspace for a Stage 2-inspired sound setup for a 2018–2023 BMW F90 M5 (4.4L twin-turbo V8).

## Target sound

- Deep, controlled V8 idle
- Stronger exhaust presence under load
- Audible turbo/induction character
- Distinct on-throttle and off-throttle behavior
- Subtle, restrained overrun character
- Interior sound balanced separately from exterior sound

## Current status

**Project scaffold only — not yet an installable vehicle mod.**

A working BeamNG implementation needs the exact F90 M5 vehicle mod and its JBeam/audio files. It also needs compatible, legally usable engine/exhaust audio samples and blend definitions. This repository currently does not contain those assets, so no sample names or finished sound settings are guessed here.

## Next required input

Provide the F90 M5 BeamNG vehicle mod ZIP (or its engine JBeam and audio folder). The sound configuration can then be adapted to the actual vehicle parts and sample names without overwriting unrelated files.

## BeamNG workflow

1. Identify the engine JBeam and the active `soundConfig` and `soundConfigExhaust` definitions.
2. Confirm the audio sample family matches a gasoline, turbocharged V8 and the target RPM range.
3. Balance engine and exhaust layers separately.
4. Tune load response and muffling before EQ.
5. Test idle, light throttle, full load, lift-off, shifts, and interior/exterior camera views.

Use BeamNG's World Editor **Audio > Engine Audio Debug** tool to tune values in-game and copy the tested values back to the JBeam files.

## References

- [BeamNG Engine Sound Tuning documentation](https://documentation.beamng.com/modding/vehicle/sections/sounds/engine_audio/)
- [BeamNG Sounds documentation](https://docs.beamng.com/modding/vehicle/sections/sounds/)

## Audio licensing

Use original recordings, audio you have permission to use, or assets with a license that permits redistribution. Do not include copyrighted recordings without permission.
