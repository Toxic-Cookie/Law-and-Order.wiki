# Investigation System

## Overview

The investigation system allows players to uncover hidden crimes, discover perpetrators, and build evidence for conviction. It combines interrogation, clue analysis, and evidence gathering into a cohesive detective gameplay experience.

**Inspired by**: Dwarf Fortress Captain of the Guard interrogation mechanics

## Related Pages
- [Crime Detection](Crime-Detection.md) - How crimes are initially detected
- [Evidence System](Evidence-System.md) - Types and uses of evidence
- [Clue System](Clue-System.md) - Physical evidence at crime scenes
- [Interrogation System](Interrogation-System.md) - Detailed interrogation mechanics
- [Trial System](Trial-System.md) - Using evidence in hearings

---

## Investigation Goals

### Primary Objectives

1. **Reveal Hidden Crimes**: Discover crimes with no witnesses
2. **Identify Perpetrators**: Link evidence to specific suspects
3. **Build Strong Cases**: Gather enough evidence for conviction
4. **Expose False Accusations**: Discover truth behind frame-ups
5. **Uncover Conspiracies**: Reveal infiltrator networks

### Success Factors

**Investigation effectiveness depends on**:
- Investigator's Social and Intellectual skills
- Quality and quantity of evidence
- Time invested in investigation
- Suspect cooperation/resistance
- Random chance (realistic uncertainty)

---

## Investigation Methods

### 1. Interrogation

**See [Interrogation System](Interrogation-System.md) for complete details**

**Quick Overview**:
- Warden or investigator questions suspect
- Social skill check vs suspect's resistance
- Can reveal hidden crimes through confession
- Provides testimonial evidence
- Risk of false confessions

### 2. Clue Analysis

**See [Clue System](Clue-System.md) for complete details**

**Quick Overview**:
- Physical evidence at crime scenes
- Requires intellectual skill to study
- Progressive revelation system (25%, 50%, 100%)
- Can point to wrong person if planted
- Degrades over time

### 3. Witness Interviews

**Future Feature** - Not yet implemented

**Planned Mechanics**:
- Interview witnesses to gather testimonies
- Cross-reference multiple accounts
- Detect contradictions and lies
- Build timeline of events

### 4. Evidence Correlation

**Linking evidence to suspects**:
- Blood samples match pawn DNA
- Footprints match shoe type
- Tool marks match weapon/tool
- Dropped items match inventory
- Witness descriptions match appearance

---

## Investigation Process

### Standard Investigation Flow

```
Crime Detected/Suspected
        ↓
Open Investigation Case
        ↓
┌───────┴────────┐
│                │
Gather Clues    Interrogate Suspects
│                │
└───────┬────────┘
        ↓
Analyze Evidence
        ↓
Identify Perpetrator(s)
        ↓
Build Case for Trial
        ↓
Conviction Decision
```

### Investigation Stages

#### Stage 1: Case Opening

Crime becomes Suspected → Criminal case created → Investigation begins

```csharp
public static CriminalCase GetOrCreateCase(Pawn pawn)
{
    var justiceManager = Find.World.GetComponent<JusticeManager>();
    var existingCase = justiceManager.GetActiveCase(pawn);

    if (existingCase != null)
    {
        // Amend existing case
        return existingCase;
    }

    // Create new case
    var newCase = new CriminalCase
    {
        caseId = justiceManager.GetNextCaseId(),
        accused = pawn,
        status = CaseStatus.UnderInvestigation,
        openedTick = Find.TickManager.TicksGame
    };

    justiceManager.RegisterCase(newCase);
    return newCase;
}
```

#### Stage 2: Evidence Gathering

**Automatic**: Clues spawn at crime scene when crime occurs
**Active**: Player assigns colonists to analyze clues
**Interrogation**: Player initiates suspect questioning

#### Stage 3: Analysis

Evidence is studied, cross-referenced, and linked to suspects:

```csharp
public void LinkClueToCase(CrimeSceneClue clue, Pawn suspect)
{
    var crimeRecord = suspect.GetCrimeRecord();
    var linkedCrime = crimeRecord.GetCrimes()
        .FirstOrDefault(c => c.tickCommitted == clue.linkedCrime.tickCommitted);

    if (linkedCrime != null && linkedCrime.state == CrimeVisibilityState.Hidden)
    {
        // Clue reveals hidden crime!
        linkedCrime.TransitionToSuspected();
        linkedCrime.evidenceStrength += clue.clueQuality * 0.3f;
    }
}
```

#### Stage 4: Conclusion

Investigation concludes when:
- Sufficient evidence gathered (evidenceStrength > 0.7)
- All clues analyzed
- Interrogation reveals truth
- Time limit expired (cold case)
- Player decides to proceed to trial

---

## Investigation Tools

### Justice Tab - Investigation View

**Access**: Main justice window → Open Cases → Select case → "Investigate" button

**Information Displayed**:
- Case summary (accused, crimes, evidence strength)
- Witness list with reliability scores
- Collected evidence (clues, confessions, testimonies)
- Investigation progress meter
- Suggested next actions

### Case Status Indicators

| Status | Description | Player Action |
|--------|-------------|---------------|
| Open | Case created, minimal investigation | Begin gathering evidence |
| UnderInvestigation | Active investigation in progress | Continue analysis/interrogation |
| InTrial | Sufficient evidence, ready for hearing | Schedule court hearing |
| Closed | Convicted or dismissed | None (case complete) |

---

## Evidence Types and Value

### Evidence Strength Contributions

| Evidence Type | Strength Added | Reliability | Notes |
|---------------|----------------|-------------|-------|
| Eyewitness (single) | +0.2 | Low | Can be biased/mistaken |
| Multiple Eyewitnesses | +0.4 | Moderate | Independent verification |
| Confession | +0.5 | High | May be coerced/false |
| Physical Clue (low quality) | +0.2 | Moderate | Depends on analysis |
| Physical Clue (high quality) | +0.4 | High | Strong forensic link |
| Caught Red-Handed | +0.6 | Very High | Direct observation |
| Planted Evidence | Variable | False | Points to wrong person! |

### Cumulative Evidence

Evidence strength accumulates across all sources:

```
Base: 0.0
+ Witness A: +0.2 (single witness) = 0.2
+ Witness B: +0.2 (second witness) = 0.4
+ Blood clue analyzed: +0.3 (high quality) = 0.7
+ Confession: +0.5 = 1.2 (capped at 1.0)

Final Evidence Strength: 1.0 (Overwhelming)
```

---

## Hidden Crime Discovery

### Confession-Based Discovery

Interrogation can reveal crimes with zero witnesses:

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

    // Social skill check
    float confessionChance = CalculateConfessionChance(interrogator, suspect);

    if (Rand.Chance(confessionChance))
    {
        var crimeToConfess = hiddenCrimes.RandomElement();
        crimeToConfess.wasConfessed = true;
        crimeToConfess.evidenceStrength = 0.7f;
        crimeToConfess.TransitionToSuspected(); // NOW visible!

        result.success = true;
        result.confessedCrime = crimeToConfess;
        return result;
    }

    result.success = false;
    result.reason = $"{suspect.LabelShort} refused to confess";
    return result;
}
```

### Clue-Based Discovery

Physical evidence can link suspects to crimes without any witnesses:

```csharp
// Clue study reveals perpetrator
private void RevealClueInformation(CrimeSceneClue clue, ClueRevelation revelation, Pawn analyst)
{
    // Roll accuracy check
    bool accurate = Rand.Chance(revelation.accuracyChance);
    Pawn pointsTo = accurate ? revelation.pointsTo : GetRandomInnocentPawn();

    // Link clue to hidden crime
    if (pointsTo != null)
    {
        LinkClueToCase(clue, pointsTo);

        // If crime was hidden, now becomes suspected
        var linkedCrime = clue.linkedCrime;
        if (linkedCrime.state == CrimeVisibilityState.Hidden)
        {
            linkedCrime.TransitionToSuspected();
        }
    }
}
```

---

## Truth Discovery

### Exposing False Accusations

Investigation can reveal when accused pawn is innocent:

```csharp
public static void CheckForTruthDiscovery(CriminalCase criminalCase, Pawn investigator)
{
    // Check each crime for false accusation
    var falseCrimes = criminalCase.crimes
        .Where(c => c.isFalseAccusation && c.visibilityState == CrimeVisibilityState.Suspected)
        .ToList();

    foreach (var crime in falseCrimes)
    {
        bool discovered = AttemptTruthDiscovery(crime, investigator);

        if (discovered)
        {
            RevealTruth(crime, criminalCase);
        }
    }
}

private static bool AttemptTruthDiscovery(Crime crime, Pawn investigator)
{
    float discoveryChance = 0.15f; // Base 15%

    // Investigator skills help
    int intellectSkill = investigator.skills?.GetSkill(SkillDefOf.Intellectual)?.Level ?? 0;
    discoveryChance += intellectSkill * 0.02f;

    int socialSkill = investigator.skills?.GetSkill(SkillDefOf.Social)?.Level ?? 0;
    discoveryChance += socialSkill * 0.015f;

    // Planted evidence can be detected
    if (crime.plantedEvidence != null && crime.plantedEvidence.Any())
    {
        float avgPlantQuality = crime.plantedEvidence.Average(e => e.clueQuality);
        discoveryChance += (1.0f - avgPlantQuality) * 0.3f; // Poor fakes easier to spot
    }

    return Rand.Chance(discoveryChance);
}
```

### Truth Reveal Consequences

When false accusation exposed:

1. **Innocent exonerated**: False charges dismissed, case closed
2. **Real perpetrator identified**: Hidden crime becomes Suspected, new case opened
3. **Social consequences**: Colony mood impacts, relationship changes
4. **Dramatic event**: Letter and notification to player

```csharp
private static void RevealTruth(Crime falseCrime, CriminalCase falseCase)
{
    Pawn innocent = falseCase.accused;
    Pawn realCriminal = falseCrime.actualPerpetrator;

    // Dismiss false charges
    falseCrime.visibilityState = CrimeVisibilityState.Dismissed;
    falseCase.Dismiss();

    // Reveal real criminal
    var realCrime = realCriminal.GetComp<CompCrimeRecord>()
        .GetHiddenCrimes()
        .FirstOrDefault(c => c.tickCommitted == falseCrime.tickCommitted);

    if (realCrime != null)
    {
        realCrime.TransitionToSuspected(falseCrime.witnesses, 0.9f);
    }

    // DRAMATIC REVEAL!
    Find.LetterStack.ReceiveLetter(
        "LetterLabelTruthRevealed".Translate(),
        "LetterTruthRevealed".Translate(innocent, realCriminal, falseCrime.crimeType),
        LetterDefOf.PositiveEvent,
        new LookTargets(new[] { innocent, realCriminal })
    );

    // Apply opinion modifiers
    ApplyTruthRevealOpinions(innocent, realCriminal, falseCrime);
}
```

---

## Investigator Roles

### Ideal Investigator Skills

**Social** (Primary):
- Interrogation success rate
- Reading suspect body language
- Detecting lies and inconsistencies
- Building rapport for confessions

**Intellectual** (Secondary):
- Clue analysis speed
- Evidence interpretation accuracy
- Connecting disparate evidence
- Identifying planted evidence

**Recommended Traits**:
- Careful: +accuracy on clue analysis
- Neurotic: +attention to detail
- Psychopath: Unaffected by disturbing evidence
- Fast Walker: Reaches crime scenes quicker

### Assigning Investigators

**Current**: Any colonist can analyze clues or perform interrogations
**Planned**: Dedicated "Investigator" work type with skill requirements

---

## Investigation Limitations

### Time Constraints

**Clue Degradation**: Physical evidence decays over time
```csharp
public class CrimeSceneClue : Thing
{
    public int ticksToDecay; // Clues fade

    public override void Tick()
    {
        base.Tick();

        ticksToDecay--;
        if (ticksToDecay <= 0)
        {
            // Clue destroyed by environment
            this.Destroy();
        }
    }
}
```

**Cold Cases**: Very old crimes become difficult to solve
```csharp
public bool isColdCase = false; // Set after 60+ days unsolved
```

### Evidence Reliability

**False Positives**: Clues can point to wrong person
- Planted evidence (intentional)
- Contamination (accidental)
- Misinterpretation (analysis error)

**False Confessions**: Suspects may confess to crimes they didn't commit
- Coercion (future feature)
- Mental breaks causing confusion
- Protecting someone else

### Investigator Limitations

**Skill Caps**:
- Low Social: Can't get confessions
- Low Intellectual: Misreads evidence
- Combined low skills: Investigation stalls

**Corruption Risk** (Planned):
- Investigators can be bribed
- Evidence tampering
- Case sabotage

---

## Investigation Strategies

### For Comprehensive Investigation

1. **Secure crime scene immediately**: Prevent evidence degradation
2. **Assign skilled investigators**: Social 8+ for interrogation, Intellectual 8+ for clues
3. **Analyze all clues before trial**: Don't rush to conviction
4. **Cross-reference evidence**: Look for contradictions
5. **Interrogate multiple suspects**: Compare stories
6. **Document everything**: Use crime notes (future feature)

### For Quick Resolution

1. **Accept witness testimony**: Trust eyewitnesses (risk of false accusation)
2. **Confession via interrogation**: High success rate with skilled warden
3. **Physical evidence priority**: Focus on highest quality clues
4. **Skip weak evidence**: Don't waste time on degraded clues

---

## Integration with Other Systems

### With Crime Detection
Hidden crimes → Investigation → Suspected crimes → Cases

### With Evidence/Clues
Crime occurs → Clues spawn → Analysis → Links to suspects

### With Interrogation
Suspects questioned → Confessions → Cases updated → Evidence added

### With Trials
Investigation complete → Evidence presented → Verdict rendered

### With Social System
Investigation failures → Wrongful convictions → Colony mood impacts

---

## Implementation Details

### Key Classes

**CriminalCase** (`Source/Core/CriminalCase.cs`):
- Tracks investigation status
- Stores evidence list
- Manages case state transitions

**InvestigationUtils** (Planned):
- Helper methods for investigation
- Evidence correlation algorithms
- Truth discovery logic

**WorldComponent_JusticeManager**:
- Global case registry
- Investigation tracking across maps
- Cold case management

### Configuration

**Investigation Settings** (future):
- Truth discovery chance (default 15%)
- Clue degradation rate (days until destroyed)
- Required evidence threshold (default 0.7)
- Cold case timer (default 60 days)

---

## Future Enhancements

**Planned Features**:
- Dedicated Investigator job type
- Investigation mini-quests/challenges
- Forensic laboratory building
- DNA testing technology (late game)
- Security camera footage review
- Accomplice network detection
- Investigation journal/notes system

**Under Consideration**:
- Player-controlled investigation dialogue trees
- Evidence board UI (pin strings connecting clues)
- Investigation skill progression
- Special investigator traits/backgrounds
- Investigation failures causing stress
- Corrupt investigator events
