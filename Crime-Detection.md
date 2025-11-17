# Crime Detection System

## Overview

The crime detection system determines how and when crimes become known to the player. It uses Real Fog of War integration to create realistic line-of-sight witness mechanics where crimes are only detected if observed by colonists with proper visibility.

**Core Principle**: ALL crimes are internally tracked regardless of detection, but only witnessed crimes become visible cases in the justice UI.

## Related Pages
- [Investigation System](Investigation-System.md) - How to investigate hidden crimes
- [Evidence System](Evidence-System.md) - Physical evidence and clues
- [Clue System](Clue-System.md) - Crime scene clue generation
- [Social System](Social-System.md) - Social impacts of crime detection

---

## Crime Visibility States

### Three-State System

All crimes exist in one of three states:

#### 1. Hidden
- Crime occurred but remains undetected
- **NOT visible in any UI**
- Internally tracked in perpetrator's crime record
- Can be discovered through interrogation or investigation
- No case opened, no punishment pending

#### 2. Suspected
- Crime has been witnessed or confessed
- **Visible in Justice UI** - "Open Cases" tab
- Case opened against perpetrator
- Investigation and trial can proceed
- Pending conviction

#### 3. Convicted
- Pawn found guilty through hearing/trial
- **Visible in Justice UI** - "Convictions" tab
- Punishment assigned and being served
- Case closed or punishment in progress

### State Transitions

**One-Way Progression** (no backward transitions):

```
Hidden → Suspected → Convicted
  ↑         ↑
  |         |
Crime    Witness/    Hearing/
Occurs   Confession   Trial
```

**Transition Triggers**:
- **Hidden → Suspected**: Witness reports OR interrogation confession OR investigation reveals
- **Suspected → Convicted**: Court hearing verdict OR player conviction decision

---

## Witness Detection System

### Real Fog of War Integration

The mod uses **Real Fog of War** to determine if colonists can see crimes as they occur.

**Requirements for Witnessing**:
1. Colonist must have line-of-sight to crime location
2. Crime location must be revealed (not in fog)
3. Distance within colonist's sight range
4. Colonist must have sight capacity (not blind)
5. Colonist cannot be the perpetrator

### Detection Process

```csharp
// When crime occurs
public static CrimeInstance OnCrimeCommitted(
    Pawn perpetrator,
    CrimeTypeDef crimeType,
    IntVec3 location,
    Map map,
    Pawn victim = null)
{
    // STEP 1: Always record internally (Hidden state)
    var crime = new CrimeInstance
    {
        perpetrator = perpetrator,
        crimeType = crimeType,
        tickCommitted = Find.TickManager.TicksGame,
        location = location,
        map = map,
        victim = victim,
        state = CrimeVisibilityState.Hidden // Start Hidden
    };

    // Store in records
    var crimeRecord = perpetrator.GetCrimeRecord();
    crimeRecord.AddCrime(crime);

    // STEP 2: Check for witnesses using Fog of War
    var witnesses = GetWitnesses(location, map, perpetrator);

    if (witnesses.Count > 0)
    {
        // Crime witnessed - transition to Suspected
        float evidence = CalculateEvidenceStrength(witnesses, location, crime);
        crime.witnesses = witnesses;
        crime.evidenceStrength = evidence;
        crime.TransitionToSuspected(witnesses);
    }
    else
    {
        // No witnesses - stays Hidden
        Log.Message($"[Crime] No witnesses - crime remains hidden");
    }

    return crime;
}
```

### Witness Line-of-Sight Check

```csharp
private static List<Pawn> GetWitnesses(IntVec3 location, Map map, Pawn perpetrator)
{
    var witnesses = new List<Pawn>();

    // Check if Real Fog of War is active
    var fogComp = map.GetComponent<MapComponentSeenFog>();
    if (fogComp == null)
    {
        Log.Warning("[Crime] Real Fog of War not found");
        return map.mapPawns.FreeColonistsSpawned
            .Where(p => p.Position.InHorDistOf(location, 20f))
            .ToList();
    }

    // Check each colonist for line of sight
    foreach (var colonist in map.mapPawns.FreeColonistsSpawned)
    {
        // Skip perpetrator
        if (colonist == perpetrator)
            continue;

        // Must be able to see
        if (!colonist.health.capacities.CapableOf(PawnCapacityDefOf.Sight))
            continue;

        // Check if location visible to player faction
        if (!fogComp.IsShown(Faction.OfPlayer, location))
            continue;

        // Check within sight range
        var watcher = colonist.TryGetComp<CompFieldOfViewWatcher>();
        if (watcher != null)
        {
            float sightRange = watcher.CalcPawnSightRange(colonist.Position, false, false);
            float distance = colonist.Position.DistanceTo(location);

            if (distance <= sightRange)
            {
                witnesses.Add(colonist);
            }
        }
    }

    return witnesses;
}
```

---

## Evidence Strength Calculation

Evidence strength (0.0 to 1.0) affects conviction likelihood and punishment severity.

### Calculation Factors

```csharp
private static float CalculateEvidenceStrength(List<Pawn> witnesses, IntVec3 location, CrimeInstance crime)
{
    if (witnesses.Count == 0)
        return 0f;

    float strength = 0f;

    // Base strength from number of witnesses
    strength += Mathf.Min(witnesses.Count * 0.2f, 0.6f); // Max 0.6 from witnesses

    // Bonus for multiple independent witnesses
    if (witnesses.Count >= 3)
        strength += 0.2f;

    // Reduce for low light conditions
    var map = crime.map;
    if (map != null)
    {
        float light = map.glowGrid.GroundGlowAt(location);
        if (light < 0.3f)
            strength *= 0.5f; // Half strength in darkness
    }

    // Bonus if caught red-handed (within 3 cells)
    if (witnesses.Any(w => w.Position.InHorDistOf(location, 3f)))
        strength += 0.3f;

    return Mathf.Clamp01(strength);
}
```

### Evidence Strength Tiers

| Strength | Quality | Typical Source |
|----------|---------|----------------|
| 0.0-0.3 | Weak | Single distant witness, poor lighting |
| 0.3-0.7 | Moderate | Multiple witnesses OR confession |
| 0.7-0.9 | Strong | Caught red-handed, multiple reliable witnesses |
| 0.9-1.0 | Overwhelming | Caught by many colonists in daylight at close range |

---

## Transitioning to Suspected

### TransitionToSuspected Method

```csharp
public void TransitionToSuspected(List<Pawn> newWitnesses = null)
{
    if (state != CrimeVisibilityState.Hidden)
    {
        Log.Warning($"Cannot transition crime to Suspected from {state}");
        return;
    }

    state = CrimeVisibilityState.Suspected;
    stateChangeTickLast = Find.TickManager.TicksGame;

    if (newWitnesses != null)
        witnesses.AddRange(newWitnesses);

    // Create or amend case
    associatedCase = CriminalCase.GetOrCreateCase(perpetrator);
    associatedCase.AddCrime(this);

    // Notify player
    Messages.Message(
        $"{perpetrator.LabelShort} suspected of {crimeType.label}",
        new LookTargets(perpetrator),
        MessageTypeDefOf.NegativeEvent
    );
}
```

### Case Association

**One Case Per Pawn Rule**: A pawn can only have one active criminal case at a time. New crimes amend the existing case.

```csharp
public static CriminalCase GetOrCreateCase(Pawn pawn)
{
    var justiceManager = Find.World.GetComponent<JusticeManager>();

    // Check for existing open case
    var existingCase = justiceManager.GetActiveCase(pawn);
    if (existingCase != null)
    {
        Log.Message($"[Case] Amending existing case #{existingCase.caseId}");
        return existingCase;
    }

    // Create new case
    var newCase = new CriminalCase
    {
        caseId = justiceManager.GetNextCaseId(),
        accused = pawn,
        status = CaseStatus.Open,
        openedTick = Find.TickManager.TicksGame
    };

    justiceManager.RegisterCase(newCase);
    return newCase;
}
```

---

## Undetected Crime Scenarios

### Common Reasons Crimes Stay Hidden

1. **No Line of Sight**
   - Crime occurs in unexplored area
   - Crime occurs behind walls/doors
   - All colonists looking away at moment of crime

2. **Darkness**
   - Crime at night without lighting
   - Deep cave/underground without torches
   - Evidence strength severely reduced

3. **Distance**
   - Crime beyond sight range of all colonists
   - Remote areas of map
   - Colonists indoors while crime outdoors

4. **Isolation**
   - Crime when all colonists busy elsewhere
   - Solo work assignments (mining alone)
   - Night shift crimes when most colonists asleep

5. **Incapacitation**
   - All potential witnesses downed/incapacitated
   - Witnesses blind or unconscious
   - Mental breaks preventing observation

### Hidden Crime Discovery

Hidden crimes can be revealed through:

1. **[Interrogation](Interrogation-System.md)**: Suspects may confess to hidden crimes
2. **[Investigation](Investigation-System.md)**: Clues can point to past crimes
3. **[Clue Analysis](Clue-System.md)**: Studying evidence reveals perpetrators
4. **False Accusations**: Wrong person accused, investigation finds real culprit

---

## Lighting and Environmental Factors

### Light Level Impact

| Light Level | Description | Evidence Modifier |
|-------------|-------------|-------------------|
| 0.0-0.3 | Darkness/Deep Shadow | ×0.5 (50% reduction) |
| 0.3-0.6 | Dim/Twilight | ×0.75 (25% reduction) |
| 0.6-1.0 | Well-Lit/Daylight | ×1.0 (no reduction) |

### Weather Effects

While not explicitly coded yet, these factors could affect detection:
- Rain/fog: Reduced sight range
- Snow: Reduced movement, delayed response
- Extreme temperatures: Fewer outdoor witnesses

---

## Special Detection Cases

### Confession-Based Detection

Interrogation can reveal Hidden crimes without any witnesses:

```csharp
public static InterrogationResult PerformInterrogation(Pawn interrogator, Pawn suspect)
{
    // Get Hidden crimes
    var hiddenCrimes = suspect.GetCrimeRecord().GetCrimes()
        .Where(c => c.state == CrimeVisibilityState.Hidden)
        .ToList();

    if (hiddenCrimes.Count > 0 && Rand.Chance(confessionChance))
    {
        var crimeToConfess = hiddenCrimes.RandomElement();
        crimeToConfess.wasConfessed = true;
        crimeToConfess.evidenceStrength = 0.7f; // Confession is strong evidence
        crimeToConfess.TransitionToSuspected(); // NOW visible

        return new InterrogationResult
        {
            success = true,
            confessedCrime = crimeToConfess
        };
    }
}
```

### Clue-Based Detection

Physical clues can reveal crimes even without witnesses (see [Clue System](Clue-System.md) for details).

### Informant Reports

Future feature: Pawns with grudges might report suspected crimes (may be false accusations).

---

## UI Visibility Rules

### Justice Tab - Open Cases

**Displays**: All crimes in Suspected state
- Crime type and victim
- Witness count
- Evidence strength
- Days since crime
- Associated case information

**Does NOT Display**: Crimes in Hidden state (by design)

### Justice Tab - Convictions

**Displays**: All crimes in Convicted state
- Crime details
- Punishment assigned
- Conviction date
- Payment/service progress

### Debug Mode (Development)

Setting `DebugSettings.showHiddenCrimes = true` reveals Hidden crimes in UI for testing purposes.

---

## Detection Failure Consequences

### Player Perspective

**Hidden crimes create strategic challenges**:
- Perpetrators remain free
- May commit more crimes
- Build criminal records invisible to player
- Discovered suddenly during interrogation
- Can create surprising conviction decisions

### Gameplay Balance

**Detection rate depends on**:
- Colony layout (open vs maze-like)
- Lighting infrastructure
- Colonist distribution
- Work schedules (day/night coverage)
- Security measures (guards, cameras future feature?)

**Optimal Detection**:
- Well-lit bases with open sight lines
- Multiple colonists in high-traffic areas
- Guard posts covering key locations
- Shift schedules ensuring 24/7 coverage

---

## Integration with Other Systems

### With Interrogation System

Hidden crimes → Confessions → Suspected crimes → Cases opened

See [Interrogation System](Interrogation-System.md) for full confession mechanics.

### With Evidence System

Crimes generate clues → Clues discovered → Evidence links to perpetrator → Crime becomes Suspected

See [Evidence System](Evidence-System.md) and [Clue System](Clue-System.md).

### With Trial System

Only Suspected crimes can proceed to trial. Hidden crimes must first be discovered.

See [Trial System](Trial-System.md) for conviction process.

### With Social System

Detection affects social dynamics:
- Witnesses gain stress from observing crimes
- Victims want justice for detected crimes
- Community morale affected by unsolved cases

See [Social System](Social-System.md) for mood impacts.

---

## Implementation Details

### Key Classes

**CrimeInstance** (`Source/Core/Crime.cs`):
- Stores crime data
- Manages visibility state
- Handles state transitions
- Links to witnesses and evidence

**CrimeDetectionSystem** (`Source/Core/CrimeDetectionSystem.cs`):
- OnCrimeCommitted event handler
- Witness detection using FoW
- Evidence strength calculation
- State transition logic

**JusticeManager** (`Source/Core/JusticeManager.cs`):
- WorldComponent tracking all crimes
- Case registry and management
- Global crime queries
- Save/load handling

### Configuration Files

**HediffDef** (`Defs/HediffDefs/Hediff_Crimes.xml`):
- Criminal record hediff definition
- Invisible to player by default
- Persists across saves

### Translation Keys

```xml
<!-- LawAndOrder_Keys.xml -->
<LAO_CrimeState_Hidden>Hidden</LAO_CrimeState_Hidden>
<LAO_CrimeState_Suspected>Suspected</LAO_CrimeState_Suspected>
<LAO_CrimeState_Convicted>Convicted</LAO_CrimeState_Convicted>
<LAO_NoWitnesses>No witnesses - crime remains hidden</LAO_NoWitnesses>
<LAO_CrimeWitnessed>Crime witnessed by {0} colonist(s)</LAO_CrimeWitnessed>
```

---

## Best Practices

### For Modders

1. **Always record crimes internally**: Even if not witnessed, store crime in perpetrator's record
2. **Use FoW integration**: Don't hardcode witness detection, use the provided system
3. **Respect state transitions**: Follow Hidden → Suspected → Convicted flow
4. **Provide discovery paths**: Hidden crimes should have ways to be revealed (interrogation, clues)

### For Players

1. **Light your base**: Good lighting improves detection dramatically
2. **Spread out colonists**: More eyes = better witness coverage
3. **Investigate prisoners**: Interrogation reveals hidden crimes before too late
4. **Check Justice tab regularly**: New cases appear when crimes detected

---

## Future Enhancements

**Planned Features**:
- Security cameras for automated detection
- Guard animals with detection bonuses
- Perception skill affecting witness accuracy
- Weather/time-of-day detection modifiers
- False witness reports (grudge-based lies)
- Anonymous tips/informants

**Under Consideration**:
- Replay system for witnessed crimes
- Multiple witness perspectives
- Contradictory witness accounts
- Evidence degradation over time
