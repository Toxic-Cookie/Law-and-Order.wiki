# Glossary

Quick reference for terms used throughout Law and Order documentation.

## Core Concepts

**Crime Visibility State**
The three possible states for any crime: Hidden (undetected), Suspected (witnessed/confessed), or Convicted (formally found guilty). See [Crime State System](Crime-State-System).

**Hidden Crime**
A crime with no witnesses that remains invisible in the UI. Can be discovered through interrogation or investigation. The pawn may "get away with it" if never discovered.

**Suspected Crime**
A crime that has been witnessed or confessed. Opens a criminal case and appears in the Justice UI. Pending player judgment.

**Convicted Crime**
A crime where the pawn has been found guilty and assigned punishment. Permanent in the pawn's record with social consequences.

## Case Management

**Criminal Case**
A collection of one or more crimes attributed to a single pawn. Only one active case per pawn at a time. New crimes amend the existing case.

**Case Amendment**
Adding additional crimes to an existing open case. Occurs when a pawn with an active case commits or is suspected of another crime.

**Case Status**
The current state of a case: Open (active investigation), UnderInvestigation (being actively examined), InTrial (being judged), or Closed (verdict reached).

**One Case Per Pawn Rule**
Design constraint that limits each pawn to a single active criminal case at any time. Simplifies UI and matches real-world legal bundling.

## Evidence & Investigation

**Evidence Strength**
A 0.0-1.0 value representing the reliability of evidence against a pawn. Calculated from witness count, distance, lighting, and other factors.

**Witness**
A colonist who had line-of-sight to a crime location via Fog of War when the crime occurred. Added to the crime's witness list.

**Line-of-Sight (LoS)**
Real Fog of War check to determine if a colonist could physically see a crime location. Considers obstructions, sight range, lighting, and weather.

**Caught Red-Handed**
Witnessed crime with evidence strength >90%. Triggers auto-conviction if enabled in settings.

**Confession**
When a suspect reveals a Hidden crime during interrogation. Transitions crime to Suspected with 70% evidence strength.

**Interrogation**
Social skill check between warden/investigator and suspect. Can reveal Hidden crimes through confession.

**Clue**
Physical evidence left at crime scenes (blood stains, footprints, tool marks). Can be studied to reveal perpetrator identity.

## Punishment

**Punishment Type**
One of five punishment categories: Imprisonment (duration-based), Fine (silver penalty), Beating (physical harm), Execution (death sentence), or Exile (banishment).

**Social Impact**
Mood effects and opinion modifiers that ripple through the colony after conviction/punishment. Affected by relationships and crime severity.

**Tantrum Spiral**
Cascading mood failures where harsh punishments cause stress, leading to more crimes, leading to more punishment. Can destroy colonies.

## False Accusations (Phase 6)

**False Accusation**
A crime attributed to the wrong pawn, either through mistaken witness identification, grudge-based lies, or intentional frame-up.

**Frame-Up**
When a criminal (especially vampires or infiltrators) deliberately plants evidence to blame an innocent pawn.

**Planted Evidence**
Fake clues placed at crime scenes to implicate a scapegoat. Can be detected during thorough investigation.

**Truth Discovery**
Investigation process that reveals false accusations and exonerates innocent pawns.

## Infiltration (Phase 6)

**Hidden Identity**
Fake name, backstory, and masked traits used by infiltrators and sanguophages to conceal their true nature.

**Infiltrator**
A hostile faction agent living in the colony under false identity, gathering intelligence and causing sabotage.

**Discovery Progress**
0-100% value tracking how close investigation is to revealing an infiltrator's true identity. Increases with behavioral clues and investigation.

**Intelligence Gathering**
Process where infiltrators scan colony defenses, wealth, schedules, and layout to transmit to hostile factions.

**Accomplice**
A colonist corrupted by an infiltrator to assist in sabotage or provide information. Recruited based on low mood and certain traits.

**Intelligence Transmission**
Event when an infiltrator leaves the map and sends gathered intel to their faction, resulting in harder future raids.

## RimWorld Integration

**Real Fog of War (FoW)**
Required dependency mod that provides line-of-sight mechanics. Used for witness detection.

**MapComponentSeenFog**
RimWorld component from FoW that tracks what each faction can see. Used to determine crime witnesses.

**Hediff**
RimWorld health condition system. Crimes are stored as Hediff_Crimes on each pawn.

**WorldComponent**
Persistent global data structure. JusticeManager is a WorldComponent storing all cases and crimes across the entire world.

**CompFieldOfViewWatcher**
Real Fog of War component on pawns that calculates sight range. Used to determine witness eligibility.

## Technical Terms

**State Transition**
Moving a crime from one visibility state to another (Hidden → Suspected or Suspected → Convicted). One-way only, no backward transitions.

**Evidence Calculation**
Formula that determines evidence strength based on witness count, distance, lighting, and circumstances.

**Witness Detection Flow**
Process of checking which colonists had line-of-sight when a crime occurred using Fog of War APIs.

**Case Registry**
Global list of all criminal cases maintained by JusticeManager WorldComponent.

**Crime Record**
Complete history of all crimes committed by a pawn, stored as part of their health (Hediff) data.

## Dwarf Fortress Terms

**DF-Inspired**
Systems adapted from Dwarf Fortress's justice mechanics, such as imperfect information, false accusations, and infiltrators.

**Tantrum Spiral**
Dwarf Fortress term for cascading mood failures. Adopted into Law and Order design philosophy.

**Imperfect Justice**
Design principle from Dwarf Fortress: justice systems should be flawed, creating emergent narratives through mistakes and injustices.

**Witness-Based Detection**
Crime detection requiring actual character observation rather than omniscient player knowledge. Core DF mechanic.

## UI Terms

**Justice Tab**
Main UI window (hotkey J) showing Open Cases, Convictions, and Settings tabs.

**Open Cases Tab**
UI panel listing all active criminal cases with Suspected crimes.

**Convictions Tab**
UI panel showing historical record of convicted cases and assigned punishments.

**Case Details**
Right panel showing accused pawn info and list of crimes in the selected case.

**Multi-Select**
UI feature allowing selection of multiple crimes for batch conviction/dismissal.

**Evidence Bar**
Visual representation of evidence strength as a percentage (0-100%).

**State Label**
Colored tag showing crime visibility state: [HIDDEN], [SUSPECTED], or [CONVICTED].

## Development Terms

**Phase**
Discrete development milestone in the implementation roadmap (e.g., Phase 1, Phase 2).

**Breaking Change**
Update that requires new game save due to incompatible data structure changes.

**Fog of War Integration**
Phase 2 milestone integrating Real Fog of War for witness detection.

**MVP**
Minimum Viable Product - Phases 0-4 providing core crime tracking, witness detection, UI, and punishment.

**Feature Complete**
All planned systems implemented (Phases 0-9), ready for beta testing.

**Public Release**
Version 1.0 launch with all features polished and balanced (Phase 10 complete).

---

**See also**:
- [Design Philosophy](Design-Philosophy) - Core concepts explained
- [Crime State System](Crime-State-System) - State definitions
- [Architecture Overview](Architecture-Overview) - Technical structure
