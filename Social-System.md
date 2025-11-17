# Social System Integration

## Overview

The social system tracks how the justice system affects colony mood, relationships, and social dynamics. Crimes, investigations, trials, and punishments all have cascading effects through the social network, creating emergent narratives and strategic decisions.

**Philosophy**: Justice isn't just mechanical - it affects how colonists feel about each other, the colony, and their leaders.

## Related Pages
- [Crime Detection](Crime-Detection.md) - How crimes affect witnesses
- [Trial System](Trial-System.md) - Mood impacts of hearings
- [Punishment System](Punishment-System.md) - Consequences of harsh/lenient justice
- [Investigation System](Investigation-System.md) - Social factors in investigations

---

## Core Social Mechanics

### Thought System Overview

**RimWorld Thoughts**: Temporary or situational mood modifiers

**Categories**:
1. **Memory Thoughts**: Time-limited, triggered by events
2. **Situational Thoughts**: Active while condition exists
3. **Opinion Modifiers**: Affect relationships between specific pawns

**Integration**: Law and Order adds ~20+ justice-related thoughts

---

## Crime-Related Mood Effects

### Witnessing Crimes

**Thought: "Witnessed Crime"**

```xml
<ThoughtDef>
  <defName>LAO_WitnessedCrime</defName>
  <stages>
    <li>
      <label>witnessed minor crime</label>
      <description>I saw someone break the rules.</description>
      <baseMoodEffect>-2</baseMoodEffect>
    </li>
    <li>
      <label>witnessed serious crime</label>
      <description>I saw someone commit a serious offense.</description>
      <baseMoodEffect>-5</baseMoodEffect>
    </li>
    <li>
      <label>witnessed horrific crime</label>
      <description>I witnessed something terrible.</description>
      <baseMoodEffect>-10</baseMoodEffect>
    </li>
  </stages>
  <durationDays>3</durationDays>
  <stackLimit>3</stackLimit>
</ThoughtDef>
```

**Application**:
```csharp
// When colonist witnesses crime
foreach (Pawn witness in crime.witnesses)
{
    int severity = crime.crimeType == CrimeType.Murder ? 2 :
                   crime.crimeType == CrimeType.Assault ? 1 : 0;

    witness.needs.mood.thoughts.memories.TryGainMemory(
        ThoughtDefOf.LAO_WitnessedCrime,
        severity
    );
}
```

### Being a Victim

**Thought: "Crime Victim"**

```xml
<ThoughtDef>
  <defName>LAO_CrimeVictim</defName>
  <stages>
    <li>
      <label>was wronged</label>
      <description>Someone committed a crime against me.</description>
      <baseMoodEffect>-8</baseMoodEffect>
    </li>
  </stages>
  <durationDays>10</durationDays>
  <stackLimit>1</stackLimit>
</ThoughtDef>
```

**Application**:
```csharp
if (crime.victim != null)
{
    crime.victim.needs.mood.thoughts.memories.TryGainMemory(
        ThoughtDefOf.LAO_CrimeVictim
    );
}
```

### Justice Served (Victim Relief)

**Thought: "Perpetrator Punished"**

```xml
<ThoughtDef>
  <defName>LAO_JusticeServed</defName>
  <stages>
    <li>
      <label>justice served</label>
      <description>The person who wronged me faced consequences.</description>
      <baseMoodEffect>+6</baseMoodEffect>
    </li>
  </stages>
  <durationDays>7</durationDays>
</ThoughtDef>
```

**Application**:
```csharp
// When perpetrator convicted
if (crime.victim != null && !crime.victim.Dead)
{
    crime.victim.needs.mood.thoughts.memories.TryGainMemory(
        ThoughtDefOf.LAO_JusticeServed
    );
}
```

---

## Investigation and Trial Mood Effects

### Conducting Hearings (Judge)

**Thought: "Conducted Court Hearing"**

```xml
<ThoughtDef>
  <defName>LAO_ConductedHearing</defName>
  <stages>
    <li>
      <label>conducted court hearing</label>
      <description>I helped deliver justice through a fair trial.</description>
      <baseMoodEffect>4</baseMoodEffect>
    </li>
  </stages>
  <durationDays>2</durationDays>
  <stackLimit>3</stackLimit>
</ThoughtDef>
```

**Stacking**: Judge can conduct multiple trials, stacking up to +12 mood

### Attending Hearings (Spectators)

**Thought: "Attended Court Hearing"**

```xml
<ThoughtDef>
  <defName>LAO_AttendedHearing</defName>
  <stages>
    <li>
      <label>attended court hearing</label>
      <description>Witnessed justice being served.</description>
      <baseMoodEffect>2</baseMoodEffect>
    </li>
  </stages>
  <durationDays>1</durationDays>
  <stackLimit>2</stackLimit>
</ThoughtDef>
```

**Application**: All spectators at ritual gain this thought

### Defendant Hearing Outcomes

**From Trial-System.md**:

| Outcome | Mood | Duration | Notes |
|---------|------|----------|-------|
| Excellent | +2 | 5 days | "Fair trial, respected process" |
| Standard | +1 | 5 days | "Justice was fair" |
| Partial | 0 | 5 days | Neutral |
| Poor | -1 | 5 days | "Trial was rushed, unfair" |

---

## Punishment-Related Mood Effects

### Debt Stress (Prisoners/Slaves)

**Situational Thought**: Active while in debt

**From Punishment-System.md**:

| Debt Amount | Mood Penalty | Label |
|-------------|--------------|-------|
| 0-249 | None | - |
| 250-499 | -1 | "minor debt stress" |
| 500-749 | -2 | "debt stress" |
| 750-999 | -3 | "significant debt stress" |
| 1000-1249 | -4 | "heavy debt stress" |
| 1250-1499 | -5 | "severe debt stress" |
| 1500-1749 | -6 | "crushing debt stress" |
| 1750+ | -8 | "impossible debt stress" |

**Implementation**:
```csharp
public class ThoughtWorker_DebtStress : ThoughtWorker
{
    protected override ThoughtState CurrentStateInternal(Pawn p)
    {
        if (!p.IsPrisonerOfColony && !p.IsSlaveOfColony)
            return ThoughtState.Inactive;

        var debtRecord = DebtUtils.TryGetDebtRecord(p);
        if (debtRecord == null || debtRecord.CurrentDebt <= 0)
            return ThoughtState.Inactive;

        int stage = (int)(debtRecord.CurrentDebt / 250f);
        stage = Math.Min(stage, 7); // Cap at stage 7

        return ThoughtState.ActiveAtStage(stage);
    }
}
```

### Debt Paid, Still Enslaved

**Situational Thought**: Active when grace period expired

```xml
<ThoughtDef>
  <defName>LAO_DebtPaidButEnslaved</defName>
  <thoughtClass>ThoughtWorker_DebtPaidButEnslaved</thoughtClass>
  <stages>
    <li>
      <label>debt paid, still enslaved</label>
      <description>I've paid my debt but remain a slave. This is unjust!</description>
      <baseMoodEffect>-6</baseMoodEffect>
    </li>
  </stages>
</ThoughtDef>
```

**Rebellion Risk**: -6 mood is significant for slaves (already unhappy from slavery)

### Colonists Witnessing Unjust Enslavement

**Situational Thought**: Active while ANY debt-free slave exists

```xml
<ThoughtDef>
  <defName>LAO_HoldingDebtFreeSlave</defName>
  <thoughtClass>ThoughtWorker_HoldingDebtFreeSlave</thoughtClass>
  <stages>
    <li>
      <label>enslaving freed debtors</label>
      <description>We're keeping someone enslaved even though they paid their debt.</description>
      <baseMoodEffect>-3</baseMoodEffect>
    </li>
  </stages>
</ThoughtDef>
```

**Application**: Affects ALL colonists simultaneously

### Released Debtor on Time

**Memory Thought**: When slave released during grace period

```xml
<ThoughtDef>
  <defName>LAO_ReleasedDebtor</defName>
  <stages>
    <li>
      <label>released debt-free prisoner</label>
      <description>We honored our commitment and released someone who paid their debt.</description>
      <baseMoodEffect>+2</baseMoodEffect>
    </li>
  </stages>
  <durationDays>5</durationDays>
  <stackLimit>3</stackLimit>
</ThoughtDef>
```

**Stacking**: Multiple releases create positive colony mood

---

## Relationship Impacts

### Opinion Modifiers

**Victim → Perpetrator**:
```csharp
// When crime committed against victim
victim.relations.TryAddOpinion(perpetrator, -50); // Large negative

// Opinion modifier (permanent until forgotten)
OpinionDefOf.LAO_CommittedCrimeAgainstMe // -40 opinion
```

**Colonist → Perpetrator** (witnessed crime):
```csharp
// Smaller opinion hit for witnesses
witness.relations.TryAddOpinion(perpetrator, -10);
```

**Colonist → Wrongly Accused**:
```csharp
// When false accusation revealed
colonist.needs.mood.thoughts.memories.TryGainMemory(
    ThoughtDefOf.LAO_InnocentlyAccused,  // +5 sympathy
    innocent
);

colonist.needs.mood.thoughts.memories.TryGainMemory(
    ThoughtDefOf.LAO_FramedInnocent,     // -15 anger at framer
    realCriminal
);
```

### Social Consequences of Unjust Convictions

**From Investigation-System.md**:

When truth discovered about false accusation:
1. **Innocent exonerated**: Colony sympathy (+5 mood toward innocent)
2. **Real criminal exposed**: Colony anger (-15 mood toward real criminal)
3. **Justice system questioned**: Temporary colony-wide mood debuff

**Implementation**:
```csharp
private static void ApplyTruthRevealOpinions(Pawn innocent, Pawn realCriminal, Crime crime)
{
    foreach (var colonist in innocent.Map.mapPawns.FreeColonists)
    {
        // Sympathy for innocent
        colonist.needs.mood.thoughts.memories.TryGainMemory(
            ThoughtDefOf.LAO_InnocentlyAccused,
            innocent
        );

        // Anger at real criminal
        colonist.needs.mood.thoughts.memories.TryGainMemory(
            ThoughtDefOf.LAO_FramedInnocent,
            realCriminal
        );
    }
}
```

---

## Social Network Effects

### Cascading Mood Impacts

**Example Scenario**: Murder case

```
Murder committed
        ↓
┌───────┴────────┐
│                │
Victim         Witnesses (3 colonists)
│                │
Death grief    -5 mood each (witnessed horrific crime)
Colony-wide    Stack limit: Can witness up to 3 crimes
        │
        ↓
Perpetrator caught
        ↓
Trial conducted
        ↓
Judge: +4 mood (conducted hearing)
Spectators (8): +2 mood each (attended hearing)
        ↓
Perpetrator enslaved (500 silver debt)
        ↓
Victim's friends: +6 mood (justice served)
        │
        ↓
Debt paid after 14 days
        ↓
Grace period: Released on day 5 (timely)
        ↓
All colonists: +2 mood (released debt-free prisoner)
Faction: +10 goodwill
```

**Net Colony Mood Impact**:
- Initial: -15 (death grief) + -15 (witnesses) = -30 colony mood
- Trial: +4 (judge) + +16 (spectators) = +20 colony mood
- Justice: +6 (victim's friends) = +6 colony mood
- Release: +2 × 10 colonists = +20 colony mood
- **Final**: +16 net mood change over 3 weeks

### Relationship Degradation Chains

**Example**: Crime affects relationships

```
Pawn A assaults Pawn B
        ↓
B → A: -50 opinion (victim of assault)
B's friends → A: -10 opinion each (sympathy for B)
B's family → A: -20 opinion each (family protection)
        ↓
Trial: A convicted, enslaved
        ↓
B: +6 mood (justice served)
B's relationships improve as A serves time
        ↓
A released after debt paid
        ↓
B → A: Still -30 opinion (permanent grudge)
A → B: -15 opinion (resentment over enslavement)
```

**Long-Term Consequence**: Permanent faction within colony

---

## Grace Period Social Dynamics

### Timely Release (Within 10 Days)

**Positive Cascade**:
1. Colonists: +2 mood (released debt-free prisoner)
2. Freed slave: Leaves peacefully
3. Faction: +10 to +15 goodwill
4. Colony reputation: +justice perception

### Overdue Release (11-20 Days)

**Negative Cascade**:
1. Colonists: -3 mood (holding freed debtor) - **ALL colonists**
2. Slave: -6 mood (debt paid, still enslaved) - **HIGH rebellion risk**
3. Faction: +5 goodwill (still released, but late)
4. Colony reputation: Mixed

### Extreme Overdue (21+ Days)

**Severe Cascade**:
1. Colonists: -3 mood (persistent, won't clear)
2. Slave: -6 mood + suppression decay → likely rebellion
3. Faction: -5 goodwill (broken promise)
4. Colony reputation: Negative
5. Possible slave death from mental break → death grief cascade

---

## Faction Relations

### Release Timing Impact

**From Punishment-System.md**:

| Days After Debt Paid | Faction Goodwill | Colony Mood |
|----------------------|------------------|-------------|
| 0-2 days | +15 | +2 per colonist |
| 3-10 days (grace) | +10 | +2 per colonist |
| 11-20 days (late) | +5 | -3 per colonist |
| 21+ days (very late) | -5 | -3 per colonist |

**Application**:
```csharp
public void OnDebtorEmancipated(Pawn freedPawn, int daysOverdue)
{
    int relationChange = 0;

    if (daysOverdue <= 2)        relationChange = 15;  // Prompt
    else if (daysOverdue <= 10)  relationChange = 10;  // Grace period
    else if (daysOverdue <= 20)  relationChange = 5;   // Late
    else                         relationChange = -5;  // Very late

    freedPawn.Faction.TryAffectGoodwillWith(Faction.OfPlayer, relationChange);
}
```

---

## Strategic Social Considerations

### Harsh vs Lenient Justice

**Harsh Justice**:
- Pros: High deterrent, high slave productivity (if managed well)
- Cons: Colony-wide stress, potential mass mental breaks, faction relations risk
- Best for: Ruthless efficiency playstyle

**Lenient Justice**:
- Pros: Positive colony mood, good faction relations, low rebellion risk
- Cons: Lower deterrent, potential repeat offenses
- Best for: Community-focused playstyle

### Balancing Social Health

**Indicators of Healthy Justice System**:
- Low overall debt amounts (< 500 silver average)
- Timely releases (within grace period)
- Few false accusations
- High colonist attendance at trials
- Positive "justice served" thoughts outweigh crime victim thoughts

**Indicators of Failing Justice System**:
- Multiple overdue slaves (grace period expired)
- High rebellion incidents
- Declining faction relations
- Colony-wide negative mood from unjust practices
- Many "holding freed debtor" thoughts

---

## Future Enhancements

**Planned**:
- Justice reputation system (colony-wide stat tracking fairness)
- Colonist roles: "Justice Advocate" (supports harsh) vs "Reformer" (supports lenient)
- Public opinion polls (see how colony feels about justice)
- Grudges between families (victim's family vs perpetrator's family)
- Forgiveness mechanics (opinion recovery over time)
- Social events: Justice debates, reform proposals

**Under Consideration**:
- Colonist ideologies affecting justice preferences (some prefer harsh, others lenient)
- Social movements (protests against unjust enslavement)
- Historical justice tracking (colony remembers past injustices)
- Martyrdom (wrongfully convicted colonists become symbols)
- Corruption detection (colonists notice if system rigged)
