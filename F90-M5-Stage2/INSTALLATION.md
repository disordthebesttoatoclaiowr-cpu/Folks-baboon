# Turning the profile into an installable mod

## Current status

This folder contains a project overview and a tuning worksheet. It is **not yet a drop-in BeamNG mod**. The repository did not contain the F90 vehicle's JBeam files or sound assets when this project was started.

## What is needed next

Provide the ZIP of the F90 M5 vehicle mod already installed in your BeamNG.drive, or provide its engine-related JBeam file(s) and sound assets. The exact part names, sound sample identifiers, and file layout must be read from that mod rather than guessed.

## Planned implementation

1. Inspect the vehicle's active engine JBeam and existing sound definitions.
2. Identify compatible sound samples and their licensing/redistribution terms.
3. Tune the engine and exhaust layers separately for idle, load, lift-off, cabin, and exterior listening.
4. Add a selectable sound setup only if the vehicle's part structure supports it.
5. Test the result in BeamNG and package it as a separate mod ZIP.

## Keep the original safe

Do not overwrite the original vehicle ZIP or base-game files. Test a separate copy and keep a backup.
