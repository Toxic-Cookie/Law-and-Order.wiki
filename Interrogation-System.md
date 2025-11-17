# Interrogation System

## Overview

The interrogation system allows wardens to question suspects and prisoners to extract confessions, reveal hidden crimes, and uncover criminal networks. Inspired by Dwarf Fortress's Captain of the Guard mechanics, interrogations use social skill checks and have varying outcomes based on multiple factors.

**Status**: Core mechanics planned for Phase 6, foundation in place

## Related Pages
- [Investigation System](Investigation-System.md) - Broader investigation mechanics
- [Crime Detection](Crime-Detection.md) - How crimes become known
- [Evidence System](Evidence-System.md) - Confessions as evidence
- [Social System](Social-System.md) - Relationship impacts

---

## Core Mechanics

### Interrogation Process

```
Player initiates interrogation
        ↓
Warden assigned to suspect
        ↓
Suspect escorted to location (if prisoner)
        ↓
Social skill check: Warden vs Suspect
        ↓
Roll for success (base 50% + modifiers)
        ↓
┌──────┴──────┐
│             │
Success      Failure
│             │
Confession   Silence
```

### Skill Check Calculation

```csharp
private static float CalculateConfessionChance(Pawn interrogator, Pawn suspect)
{
    float confessionChance = 0.5f; // Base 50%

    // Interrogator social skill
    float interrogatorSkill = interrogator.skills.GetSkill(SkillDefOf.Social).Level;
    confessionChance += interrogatorSkill * 0.05f; // +5% per level

    // Suspect social resistance
    float suspectResistance = suspect.skills.GetSkill(SkillDefOf.Social).Level;
    confessionChance -= suspectResistance * 0.05f; // -5% per level

    // Relationship modifier
    float opinion = suspect.relations.OpinionOf(interrogator);
    if (opinion < 0)
        confessionChance -= 0.2f; // -20% if suspect dislikes interrogator
    else if (opinion > 50)
        confessionChance += 0.1f; // +10% if suspect likes interrogator

    // Suspect mood affects willingness
    float mood = suspect.needs?.mood?.CurLevelPercentage ?? 0.5f;
    if (mood < 0.3f)
        confessionChance += 0.15f; // Broken spirit confesses easier
    else if (mood > 0.7f)
        confessionChance -= 0.1f; // High morale resists better

    // Traits
    if (suspect.story.traits.HasTrait(TraitDefOf.Psychopath))
        confessionChance -= 0.2f; // Psychopaths don't break easily

    if (suspect.story.traits.HasTrait(TraitDefOf.Kind))
        confessionChance += 0.1f; // Kind pawns more likely to confess

    return Mathf.Clamp01(confessionChance);
}
```

---

## Interrogation Outcomes

### Successful Interrogation

```csharp
public static InterrogationResult PerformInterrogation(Pawn interrogator, Pawn suspect)
{
    var result = new InterrogationResult { suspect = suspect };

    // Get all Hidden crimes
    var hiddenCrimes = suspect.GetCrimeRecord().GetCrimes()
        .Where(c => c.state == CrimeVisibilityState.Hidden && c.canBeInvestigated)
        .ToList();

    if (hiddenCrimes.Count == 0)
    {
        result.success = false;
        result.reason = "No hidden crimes to confess";
        return result;
    }

    float confessionChance = CalculateConfessionChance(interrogator, suspect);

    if (Rand.Chance(confessionChance))
    {
        // SUCCESS: Confess to random hidden crime
        var crimeToConfess = hiddenCrimes.RandomElement();

        crimeToConfess.wasConfessed = true;
        crimeToConfess.evidenceStrength = Mathf.Max(crimeToConfess.evidenceStrength, 0.7f);
        crimeToConfess.TransitionToSuspected(); // Hidden → Suspected

        result.success = true;
        result.confessedCrime = crimeToConfess;
        result.reason = $"{suspect.LabelShort} confessed to {crimeToConfess.crimeType.label}";

        // Notification
        Messages.Message(
            "LAO_InterrogationSuccess".Translate(interrogator, suspect, crimeToConfess.crimeType.label),
            new LookTargets(new[] { interrogator, suspect }),
            MessageTypeDefOf.PositiveEvent
        );

        return result;
    }
    else
    {
        // FAILURE: Refused to confess
        result.success = false;
        result.reason = $"{suspect.LabelShort} refused to confess";

        Messages.Message(
            "LAO_InterrogationFailed".Translate(interrogator, suspect),
            new LookTargets(new[] { interrogator, suspect }),
            MessageTypeDefOf.NeutralEvent
        );

        return result;
    }
}

public class InterrogationResult
{
    public Pawn suspect;
    public bool success;
    public CrimeInstance confessedCrime;
    public string reason;
}
```

### Possible Outcomes

| Outcome | Chance | Effect | Notes |
|---------|--------|--------|-------|
| **Confession** | Variable (30-70%) | Hidden crime revealed, evidence +0.7 | Suspect broke under questioning |
| **Partial Info** | 20% | Clues or hints provided | Future feature |
| **Silence** | Variable (30-70%) | No information gained | Suspect resisted |
| **False Confession** | 5% (future) | Confesses to crime didn't commit | Protecting someone or coerced |
| **Corruption** | 1% (future) | Interrogator bribed/turned | Smart infiltrators only |

---

## Hidden Crime Revelation

### Why Interrogation Matters

Many crimes occur without witnesses (Hidden state). Interrogation is the primary way to discover these crimes:

**Hidden Crime Scenarios**:
- Crime in unexplored area
- Night crimes with no guards on duty
- Isolated crimes (remote mining, solo work)
- Crimes by intelligent criminals who avoid witnesses

### Confession Impact on Case

```csharp
// When confession successful
crimeToConfess.wasConfessed = true;
crimeToConfess.evidenceStrength = Math.Max(current, 0.7f); // High evidence from confession
crimeToConfess.TransitionToSuspected(); // NOW visible in UI

// Create or amend criminal case
var criminalCase = CriminalCase.GetOrCreateCase(suspect);
criminalCase.AddCrime(crimeToConfess);
```

**Result**:
- Crime moves from Hidden → Suspected
- Case opened or amended
- Player can now proceed to trial
- Evidence strength typically 0.7 (Strong)

---

## Interrogation Locations

### Valid Interrogation Spaces

**Current**: Any location where warden can reach suspect
**Planned**: Dedicated interrogation rooms with bonuses

**Future Interrogation Room**:
```
Required:
- Chair for suspect
- Chair for interrogator
- Enclosed space (4 walls + door)

Bonuses:
- Recording device: +5% confession chance
- Intimidating decor: +10% confession chance
- Comfortable furniture: -5% (suspect more relaxed)
- Bright lighting: +5% (psychological pressure)
```

### Interrogation Job Flow

```csharp
public class JobDriver_Interrogate : JobDriver
{
    private const int INTERROGATION_DURATION = 2500; // ~40 seconds

    protected override IEnumerable<Toil> MakeNewToils()
    {
        // Escort suspect (if prisoner)
        if (TargetA.Thing is Pawn suspect && suspect.IsPrisoner)
        {
            yield return Toils_Haul.StartCarryThing(TargetIndex.A);
            yield return Toils_Haul.CarryHauledThingToCell(TargetIndex.B); // Interrogation location
            yield return Toils_Haul.PlaceHauledThingInCell(TargetIndex.B, null, false);
        }

        // Go to interrogation location
        yield return Toils_Goto.GotoCell(TargetIndex.B, PathEndMode.OnCell);

        // Perform interrogation
        Toil interrogate = new Toil();
        interrogate.initAction = delegate()
        {
            interrogate.ticksLeftThisToil = INTERROGATION_DURATION;
        };

        interrogate.tickAction = delegate()
        {
            // Visual: pawns facing each other, talking
            if (pawn.IsHashIntervalTick(120))
            {
                MoteMaker.ThrowText(pawn.Position.ToVector3(), pawn.Map, "?", Color.white);
            }
        };

        interrogate.defaultCompleteMode = ToilCompleteMode.Delay;
        interrogate.defaultDuration = INTERROGATION_DURATION;

        interrogate.AddFinishAction(delegate()
        {
            // Perform interrogation check
            Pawn suspect = TargetA.Thing as Pawn;
            var result = InterrogationSystem.PerformInterrogation(pawn, suspect);

            // Apply results...
        });

        interrogate.socialMode = RandomSocialMode.Off; // No casual chat during interrogation

        yield return interrogate;

        // Return suspect to cell (if prisoner)
        // TODO: Implement
    }
}
```

---

## Suspect Resistance

### Resistance Factors

**High Resistance** (harder to break):
- High Social skill (trained negotiator)
- Psychopath trait (no empathy, no guilt)
- High mood (confident, unbroken)
- Dislikes interrogator (won't cooperate)
- Protecting someone (loyalty)
- Infiltrator training (future)

**Low Resistance** (easier to break):
- Low Social skill (poor liar)
- Kind trait (guilty conscience)
- Low mood (broken spirit, desperate)
- Likes interrogator (wants to please)
- Multiple crimes weighing on conscience
- No loyalty to organization

### Breaking Point System (Future)

**Planned Mechanic**:
```csharp
public class CompResistance : ThingComp
{
    public float resistanceRemaining = 1.0f; // 1.0 = full resistance, 0.0 = broken

    public void ApplyInterrogationPressure(float amount)
    {
        resistanceRemaining -= amount;

        if (resistanceRemaining <= 0f)
        {
            // Suspect broken, will confess to everything
            BreakSuspect();
        }
    }
}
```

**Multiple interrogations wear down resistance**:
- Each interrogation: -0.15 resistance
- Recovery over time: +0.05/day
- Broken suspects confess to ALL crimes

---

## Interrogator Skills and Training

### Ideal Interrogator Profile

**Primary Skill**: Social 10+
- Each level: +5% confession chance
- Expert interrogators (15+): +75% bonus

**Secondary Skills**:
- Intellectual (reading body language): Future bonus
- Shooting (intimidation factor): Future bonus

**Ideal Traits**:
- Psychopath: Unaffected by suspect's distress
- Beautiful: +opinion bonus from suspect
- Careful: Better at detecting lies (future)
- Neurotic: Notices small details (future)

**Bad Traits**:
- Kind: -10% (too sympathetic)
- Ugly: -opinion malus
- Abrasive: Antagonizes suspects

### Interrogation Specialization (Future)

**Planned**: Colonists gain XP in interrogation separate from general Social skill

**Benefits**:
- Interrogation level 1-5: Basic (+0% bonus)
- Interrogation level 6-10: Trained (+10% bonus)
- Interrogation level 11-15: Expert (+25% bonus)
- Interrogation level 16-20: Master (+40% bonus)

---

## False Confessions

### When False Confessions Occur

**Planned Mechanic** (not yet implemented):

**Triggers**:
1. **Protecting Someone**: Suspect confesses to protect loved one
2. **Coercion**: Excessive interrogation pressure (future torture mechanics)
3. **Mental Break**: Suspect confused, confesses to anything
4. **Framing**: Suspect deliberately gives false confession as part of plan

**Detection**:
```csharp
private static bool IsFalseConfession(Pawn suspect, Crime crime)
{
    // Check if suspect could have committed crime
    bool hadOpportunity = WasAtLocation(suspect, crime.location, crime.tickCommitted);
    bool hadMotive = HasMotiveAgainst(suspect, crime.victim);

    if (!hadOpportunity && !hadMotive)
    {
        // Likely false confession
        return Rand.Chance(0.6f); // 60% chance of detection
    }

    return false;
}
```

### Consequences

- Innocent convicted based on false confession
- Real perpetrator remains free
- Investigation may eventually reveal truth
- Colony morale impact when discovered

---

## Interrogation UI

### Initiating Interrogation

**From Justice Tab**:
1. Open Justice window
2. Select criminal case
3. Click "Interrogate" button
4. Choose warden (if multiple available)
5. Interrogation job queued

**From Prisoner Tab** (future):
1. Select prisoner
2. Click "Interrogate" button
3. Warden automatically assigned
4. Interrogation scheduled

### Interrogation Results Display

```
Interrogation Result
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Interrogator: Warden Sarah (Social 12)
Suspect: Marcus the Raider

Outcome: SUCCESS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Confession: Murder of Colonist Bob
Evidence Strength: 70% (Strong)

Marcus confessed to killing Bob during
a raid 5 days ago. Case has been updated.

[View Case] [Close]
```

---

## Integration with Other Systems

### With Crime Detection
Hidden crimes → Interrogation → Confession → Suspected crimes → Cases opened

### With Investigation
Investigation identifies suspects → Interrogation for confirmation → Build evidence

### With Evidence System
Confession = Strong evidence (+0.7 strength) → Affects trial outcome

### With Trial System
Confessed crimes → Higher conviction rate → Harsher sentences possible

### With Social System
Failed interrogations → Suspect opinion decreases → Future interrogations harder

---

## Dwarf Fortress Inspiration

### Key DF Mechanics Adapted

**Captain of the Guard Role**:
- DF: Dedicated interrogator NPC
- RimWorld: Any warden can interrogate

**Social Skill Checks**:
- DF: Captain's social skills vs suspect's resistance
- RimWorld: Same concept, adapted to RimWorld skill system

**Organization Membership Revelation**:
- DF: Interrogation reveals villain networks
- RimWorld: Future feature - reveal accomplices and conspiracies

**Corruption Risk**:
- DF: Suspect can bribe/turn Captain during interrogation
- RimWorld: Planned for Phase 6+ (infiltrator mechanics)

### Not Adapted from DF

**Torture**: DF doesn't have torture; neither will this mod
**Forced Confessions**: Planned as optional negative mood factor, not guaranteed success
**Interrogation Locations**: DF doesn't require special rooms; we plan to add bonuses for them

---

## Translation Keys

```xml
<!-- Interrogation Messages -->
<LAO_InterrogationSuccess>{0} successfully interrogated {1}. {1} confessed to {2}.</LAO_InterrogationSuccess>
<LAO_InterrogationFailed>{0} interrogated {1}, but {1} refused to confess.</LAO_InterrogationFailed>
<LAO_InterrogationNoCrimes>{0} has no hidden crimes to confess.</LAO_InterrogationNoCrimes>

<!-- UI -->
<LAO_InterrogateButton>Interrogate</LAO_InterrogateButton>
<LAO_InterrogationChance>Confession Chance: {0}%</LAO_InterrogationChance>
<LAO_SelectInterrogator>Select Interrogator</LAO_SelectInterrogator>

<!-- Results -->
<LAO_ConfessionObtained>Confession Obtained</LAO_ConfessionObtained>
<LAO_SuspectResisted>Suspect Resisted</LAO_SuspectResisted>
```

---

## Future Enhancements

**Phase 6+**:
- Interrogation rooms with bonuses
- Multiple interrogation attempts wearing down resistance
- False confession detection system
- Interrogation specialization/leveling
- Good cop/bad cop tactics (two interrogators)
- Lie detector technology (late game)
- Interrogation recordings for evidence

**Under Consideration**:
- Interrogation mini-game (dialogue choices)
- Suspect stress tracking during interrogation
- Interrogator fatigue (can't interrogate all day)
- Torture methods (with severe mood penalties)
- Legal representation for suspects (defense attorney)
- Interrogation observation (training junior wardens)
