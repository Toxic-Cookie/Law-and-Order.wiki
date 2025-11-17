# Crime State System

## Overview

The crime visibility state system is the foundation of Law and Order's investigation mechanics. Every crime exists in one of three states that determine player visibility and justice system behavior.

**Design Decision**: All crimes are always recorded internally, but visibility to the player and justice system depends on witness mechanics and investigation results.

## The Three States

### 1. Hidden

**Definition**: Crime occurred but remains undetected by the justice system.

**Conditions**:
- No colonist had line of sight when crime occurred (FoW check failed)
- Crime happened during fast forward (no witnesses processed)
- Crime happened off-screen (outside colony area)
- Witnesses died before reporting
- Witness chose not to report (future feature)

**Behavior**:
- **NOT shown in UI** - player has no indication it happened
- Tracked internally in pawn's crime record
- Can be discovered through:
  - Confession during interrogation
  - Circumstantial evidence investigation
  - Accidental discovery
  - Other crimes revealing this one
- **Pawn can get away with it** if never discovered

**Example Scenarios**:
```
- Colonist steals silver while everyone is asleep (no witnesses)
- Raider murders a colonist in darkness with no one nearby
- Mental break vandalism in unmapped area
- Vampire drains blood from isolated victim
```

### 2. Suspected

**Definition**: Crime was witnessed and reported, case opened or amended.

**Conditions**:
- At least one colonist witnessed the crime (FoW check passed)
- Witness successfully reported to authorities
- Confession obtained during interrogation
- Evidence discovered linking pawn to crime

**Behavior**:
- **Shown in UI** with "Suspected" designation
- Case opened against pawn (or existing case amended)
- Only ONE case per pawn at a time (can have multiple crimes in one case)
- Pending investigation/trial
- Can still be dismissed if:
  - Evidence insufficient
  - False accusation discovered
  - Player decides to drop charges

**UI Display**:
```
[Pawn Name] - SUSPECTED
├─ Murder (2 witnesses, high confidence)
├─ Theft (1 witness, low confidence)
└─ Assault (0 witnesses, confession only)
```

**Example Scenarios**:
```
- Colonist seen punching another during tantrum
- Raider witnessed shooting colonist
- Thief caught on surveillance camera
- Suspect confesses to theft during interrogation
```

### 3. Convicted

**Definition**: Pawn has been found guilty and assigned consequences.

**Conditions**:
- Player manually convicted pawn
- Automatic conviction (mandate violations, caught red-handed)
- Trial resulted in guilty verdict
- **Can be FALSE CONVICTION** - wrong pawn convicted

**Behavior**:
- **Shown in UI** with "Convicted" designation
- Punishment assigned and pending/in-progress
- Crime record permanent
- Social consequences active:
  - Victim satisfaction/dissatisfaction
  - Witnesses react to verdict
  - Colony-wide mood effects

**UI Display**:
```
[Pawn Name] - CONVICTED
├─ Murder → Death Sentence (pending)
├─ Theft → 5 days imprisonment (day 2/5)
└─ Assault → Beating (completed)
```

**Example Scenarios**:
```
- Murderer convicted and sentenced to execution
- Thief convicted to imprisonment
- Innocent pawn falsely convicted of vampire's murder
- Raider convicted of war crimes
```

## State Transitions

### State Diagram

```
┌─────────┐
│ Hidden  │──┐
└─────────┘  │
     │       │
     │ Witnessed / Confession
     │       │
     ▼       │
┌───────────┐│
│ Suspected ││
└───────────┘│
     │       │
     │ Convicted
     │       │
     ▼       │
┌───────────┐│
│ Convicted ││
└───────────┘│
     │       │
     │ (No backward transitions)
     ▼       ▼
```

### Transition Rules

#### Hidden → Suspected
**Triggers**:
- Witness reports crime (FoW check: colonist had LoS)
- Interrogation yields confession
- Evidence discovered during investigation
- Another pawn reports seeing it

**Requirements**:
- At least one piece of evidence OR witness testimony

**Cannot Reverse**: Once suspected, cannot return to hidden

#### Suspected → Convicted
**Triggers**:
- Player manually convicts via UI
- Automatic conviction (mandate violations)
- Trial results in guilty verdict
- Caught red-handed (100% evidence)

**Requirements**:
- Case must be in "Suspected" state
- At least one crime in the case

**Cannot Reverse**: Once convicted, cannot return to suspected

#### Hidden → Hidden (Stays Hidden)
**Conditions**:
- No witnesses ever find out
- Interrogations never reveal it
- Investigation never uncovers it
- Pawn dies with secret intact

**Result**: Crime never enters justice system, pawn "gets away with it"

## Case Management

### One Case Per Pawn Rule

**Design Decision**: Only one active case allowed per pawn at a time, but can contain multiple crimes.

**Rationale**:
- Simplifies UI presentation
- Matches real-world legal bundling
- Reduces cognitive load
- Easier to track case status

### Amending Cases

**When a new crime is discovered**:
1. Check if pawn has active case
2. If YES: Add crime to existing case
3. If NO: Create new case with crime

**Example**:
```
Day 1: Bob suspected of theft
  → Case #1 opened: Bob [Theft]

Day 3: Bob suspected of assault
  → Case #1 amended: Bob [Theft, Assault]

Day 5: Bob convicted
  → Case #1 closed: Bob convicted of Theft + Assault

Day 7: Bob suspected of murder
  → Case #2 opened: Bob [Murder]
  (New case because previous case closed)
```

## Integration with Fog of War

### Witness Detection Flow

Crime detection depends entirely on colonist visibility through Real Fog of War:

1. **Crime Occurs** - Always recorded internally
2. **FoW Check** - Check which colonists can see the location
3. **Line of Sight** - Verify colonists have unobstructed view
4. **Sight Range** - Calculate effective sight distance (modified by light, weather)
5. **Witness List** - Build list of valid witnesses
6. **Evidence Calculation** - Determine evidence strength (0.0-1.0)
7. **State Assignment**:
   - Witnesses found → Suspected
   - No witnesses → Hidden

### Evidence Strength Calculation

Evidence strength determines conviction confidence:

**Factors**:
- **Witness Count**: More witnesses = stronger evidence
- **Distance**: Closer witnesses = more reliable
- **Light Level**: Darkness reduces evidence quality
- **Weather**: Rain/fog reduces visibility
- **Caught Red-Handed**: Within 3 tiles = massive bonus

**Formula**:
```
Base: 0.3 + (0.15 × witness count), capped at 0.8
+ Close witness bonus: +0.2 (within 5 tiles)
× Darkness penalty: ×0.6 if light < 0.3
+ Corroboration: +0.1 for 2+ witnesses
= Evidence Strength (0.0-1.0)
```

## Investigation Mechanics

### Revealing Hidden Crimes

**Interrogation System**:
- Social skill check: Interrogator vs Suspect
- Success reveals random hidden crime
- Crime transitions Hidden → Suspected
- Evidence strength set to 0.7 (confession)
- Case opened or amended

**Investigation System**:
- Search crime scene for clues
- Intellectual skill affects success
- Discovered evidence points to perpetrator
- May reveal previously hidden crimes

**Confession Chance Modifiers**:
- Interrogator social skill: +5% per level
- Suspect social skill: -5% per level
- Relationship: -20% if suspect dislikes interrogator
- Base chance: 50%

## UI Presentation

### Justice Tab Display

**Open Cases Tab**:
- Lists all Suspected cases
- Shows crime count per case
- Evidence strength visualized as percentage bars
- Witness count displayed
- Action buttons: Convict, Dismiss, Investigate

**Convictions Tab**:
- Lists all Convicted cases
- Shows assigned punishments
- Displays punishment progress
- Historical record

**Hidden Crimes**:
- Never displayed in normal UI
- Only visible in god mode/dev mode (if enabled)
- Tracked for statistics and debugging

### Individual Crime Display

```
Crime: Theft
Status: [SUSPECTED]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Perpetrator: Bob (Colonist)
Victim: Silver stockpile (-500 silver)
Date: Day 5, Hour 14
Location: Warehouse (x:123, z:456)

Evidence:
├─ Witnesses: 2
│  ├─ Alice (high confidence)
│  └─ Charlie (medium confidence)
├─ Evidence Strength: 75%
└─ Confession: No

Actions:
[Convict] [Dismiss] [Interrogate Bob]
```

## Example Scenarios

### Scenario 1: Hidden → Suspected → Convicted

```
Day 1, 02:00: Bob steals silver while everyone sleeps
  → Crime recorded internally
  → No witnesses (all colonists asleep, no LoS)
  → State: HIDDEN
  → UI: Nothing shown

Day 3, 14:00: Alice interrogates Bob about suspicious wealth
  → Bob confesses to theft
  → State: HIDDEN → SUSPECTED
  → Case #1 opened: Bob [Theft]
  → UI: Shows case with confession evidence

Day 5, 10:00: Player convicts Bob
  → State: SUSPECTED → CONVICTED
  → Punishment: 3 days imprisonment
  → Case #1 closed
  → UI: Moved to Convictions tab
```

### Scenario 2: False Conviction

```
Day 1, 02:00: Vampire drains Alice
  → Crime recorded internally (Vampire is perpetrator)
  → No witnesses (darkness, isolated victim)
  → State: HIDDEN
  → UI: Nothing shown

Day 1, 03:00: Vampire files false report blaming Bob
  → Crime instance created: Bob as perpetrator (FALSE)
  → Vampire listed as "witness"
  → State: SUSPECTED (false accusation)
  → Case #1 opened: Bob [Murder]
  → UI: Shows Bob suspected of Alice's murder

Day 2, 10:00: Player convicts Bob (wrong person!)
  → State: SUSPECTED → CONVICTED
  → Punishment: Execution
  → Case #1 closed
  → UI: Bob shown as convicted murderer
  → Bob.crimes[0].falseConviction = true (tracked)

Result: Wrong pawn executed, vampire still free, real crime stays HIDDEN
```

### Scenario 3: Gets Away With It

```
Day 1, 03:00: Bob steals silver
  → Crime recorded internally
  → No witnesses (darkness, everyone asleep)
  → State: HIDDEN
  → UI: Nothing shown

Day 5, 10:00: Alice interrogates Bob
  → Bob refuses to confess (social skill check failed)
  → State: HIDDEN (stays hidden)
  → UI: Nothing shown

Day 10: Bob dies of plague
  → Crime remains in internal records
  → State: HIDDEN (died with secret)
  → UI: Never shown
  → Bob got away with it
```

## Summary

The three-state system creates the perfect balance between:
- **Internal simulation depth** - All crimes tracked
- **Player-facing clarity** - Only show relevant information
- **Emergent narratives** - Pawns can get away with crimes
- **Investigation gameplay** - Discovery creates drama
- **False convictions** - System is intentionally imperfect

This is the foundation that makes Law and Order a Dwarf Fortress-style experience!
