# Trial System (Court Hearings)

## Overview

The trial system uses RimWorld's ritual system (via Custom Ritual Framework) to conduct court hearings where evidence is presented, guilt determined, and sentences assigned. Court quality affects outcomes, creating strategic decisions about when and how to conduct trials.

**Implementation**: Integrated with Custom Ritual Framework (CRF), fully functional

## Related Pages
- [Evidence System](Evidence-System.md) - Evidence presented at trial
- [Punishment System](Punishment-System.md) - Sentences assigned
- [Prison System](Prison-System.md) - Where convicted serve time
- [Social System](Social-System.md) - Mood impacts of trials

---

## Courtroom Setup

### Minimum Requirements

**Essential Components**:
1. Enclosed room (walls + door)
2. At least 10 cells of space (MIN_COURTROOM_SIZE)
3. Judge's Bench (designated table)
4. At least one sittable furniture piece
5. Must be indoors

### Designating a Courtroom

**Step 1: Mark Judge's Bench**
- Build table/desk in courtroom
- Right-click table → "Designate as Judge's Bench"
- Table becomes ritual target

**Step 2: Assign Chair Roles** (via CompCourtroomChair)
- Judge chair (required)
- Defendant chair (required)
- Victim chair (optional)
- Jury chairs (optional, max 12)
- Spectator chairs (optional)

### Recommended Layout

```
┌─────────────────────────┐
│  [S] [S] [S] [S] [S]    │  S = Spectator chairs
│                          │
│  [J] [J] [J] [J] [J]    │  J = Jury chairs (optional)
│                          │
│       [D] [V]            │  D = Defendant, V = Victim
│                          │
│   [====Judge's====]      │  Judge's Bench (table)
│        [Jg]              │  Jg = Judge chair
│                          │
│         [Door]           │
└─────────────────────────┘
```

---

## Hearing Process

### Initiating a Hearing

**From Justice UI**:
1. Open Justice window → Active Criminals tab
2. Select criminal with open case
3. Click "Schedule Hearing" button
4. System validates courtroom exists
5. RimWorld ritual dialog opens
6. Assign roles (Judge, Defendant, optional Jury/Victim)
7. Click "Begin Ritual"

### Ritual Flow

```
Player clicks "Begin Hearing"
        ↓
Validates courtroom exists
        ↓
Creates/gets ritual precept in ideology
        ↓
Opens RimWorld ritual dialog
        ↓
Player assigns roles
        ↓
Ritual starts
        ↓
Stage 0: Judge escorts prisoner (variable duration)
        ↓
Stage 1: Hearing proceedings (2500-3500 ticks)
        ↓
CRF calculates quality (0.0-1.0)
        ↓
CRF selects outcome based on quality
        ↓
PostCleanup() applies debt modifications
        ↓
Updates criminal record
        ↓
Prisoner returned to cell
```

### Ritual Roles

| Role | Required? | Capability | Notes |
|------|-----------|------------|-------|
| Judge | YES | Prisoner escort | Must be colonist, conducts hearing |
| Defendant | YES | Prisoner role | The accused, automatically assigned |
| Victim | NO | Spectator | Crime victim, optional participant |
| Jury | NO | Spectator | Up to 12 jury members (future voting) |
| Spectators | Auto | Automatic | Colonists attend if available |

### Ritual Stages

**Stage 0: Escort** (duration varies)
- Judge picks up prisoner
- Carries to courtroom
- Delivers to Judge's Bench
- Prisoner positioned at defendant chair

**Stage 1: Hearing** (2500-3500 ticks, ~1-2 in-game hours)
- All participants spectate ritual target
- Social interactions occur
- Quality calculated throughout
- Ends at 100% duration completion

---

## Hearing Quality System

### Quality Calculation

CRF automatically calculates ritual quality (0.0-1.0) based on:
- **Ritual seats**: More/better seating = higher quality
- **Participant count**: Full attendance = higher quality
- **Expectations**: Colony's ideo expectation thresholds
- **Room impressiveness**: Better rooms = higher quality (minor factor)

### Quality-Based Outcomes

**Reframed System** (November 2025 update):

| Outcome | Positivity | Chance | Debt Modifier | Repayment Speed | Effects |
|---------|-----------|--------|---------------|-----------------|---------|
| **Poor Quality** | -2 | 10% | -25% debt | 0.6x (slow) | +20% suppression, -1 will, -1 mood (5 days) |
| **Partial Quality** | -1 | 25% | -15% debt | 1.0x (normal) | +10% suppression, -0.5 will, 0 mood (5 days) |
| **Standard Quality** | +1 | 50% | No change | 1.15x (faster) | +5% suppression, +1 mood (5 days) |
| **Excellent Quality** | +2 | 15% | +10% debt | 1.4x (fastest) | +2% suppression, +2 mood (5 days) |

**Key Balance Change**:
- High quality → harsher sentence BUT faster repayment (motivated slave)
- Low quality → lenient sentence BUT slower repayment (demoralized slave)
- **Result**: Similar total labor value, eliminates sabotage exploit

**Example (500 silver debt)**:
- Excellent: 550 silver @ 49/day = ~11 days total servitude
- Poor: 375 silver @ 21/day = ~18 days total servitude

### Outcome Detection

```csharp
public class RitualBehaviorWorker_CourtHearing : RitualBehaviorWorker
{
    protected override void PostCleanup(LordJob_Ritual ritual)
    {
        // Detect outcome from memory applied to defendant
        Pawn defendant = GetDefendant(ritual);
        HearingOutcome outcome = DetectOutcomeFromMemories(defendant);

        // Apply debt modifications
        var debtRecord = DebtUtils.TryGetDebtRecord(defendant);
        if (debtRecord != null)
        {
            HearingUtils.ApplyHearingOutcome(debtRecord, outcome);
        }

        // Enslave if debt > 0
        if (debtRecord.CurrentDebt > 0 && !defendant.IsSlaveOfColony)
        {
            EnslaveDebtor(defendant);
        }
    }

    private HearingOutcome DetectOutcomeFromMemories(Pawn defendant)
    {
        var memories = defendant.needs?.mood?.thoughts?.memories;
        if (memories == null) return HearingOutcome.Standard;

        if (memories.GetFirstMemoryOfDef(ThoughtDefOf.LAO_HearingExcellent) != null)
            return HearingOutcome.Excellent;
        if (memories.GetFirstMemoryOfDef(ThoughtDefOf.LAO_HearingStandard) != null)
            return HearingOutcome.Standard;
        if (memories.GetFirstMemoryOfDef(ThoughtDefOf.LAO_HearingPartial) != null)
            return HearingOutcome.Partial;
        if (memories.GetFirstMemoryOfDef(ThoughtDefOf.LAO_HearingPoor) != null)
            return HearingOutcome.Poor;

        return HearingOutcome.Standard; // Fallback
    }
}
```

---

## Debt Assignment and Modification

### Initial Debt Calculation

**From Contraband System** (before hearing):
```csharp
int totalDebt = ContrabandManager.CalculateContrabandPenalty(prisoner);
DebtUtils.AddDebt(prisoner, totalDebt, "Contraband possession");
```

**From Crime Severity** (future):
```csharp
// Murder: 500-1000 silver
// Assault: 50-150 silver based on damage
// Theft: Item value × 1.5
```

### Hearing Outcome Application

```csharp
public static void ApplyHearingOutcome(Hediff_Debt debtRecord, HearingOutcome outcome)
{
    float currentDebt = debtRecord.CurrentDebt;
    float debtModifier = outcome switch
    {
        HearingOutcome.Poor => -0.25f,      // -25% debt
        HearingOutcome.Partial => -0.15f,   // -15% debt
        HearingOutcome.Standard => 0f,      // No change
        HearingOutcome.Excellent => 0.10f,  // +10% debt
        _ => 0f
    };

    float newDebt = currentDebt * (1f + debtModifier);
    debtRecord.SetDebt(newDebt, $"Court hearing: {outcome}");

    // Set repayment speed multiplier
    debtRecord.repaymentSpeedMultiplier = outcome switch
    {
        HearingOutcome.Poor => 0.6f,
        HearingOutcome.Partial => 1.0f,
        HearingOutcome.Standard => 1.15f,
        HearingOutcome.Excellent => 1.4f,
        _ => 1.0f
    };
}
```

---

## Courtroom Validation

### Validation Methods

```csharp
public static class CourtroomUtils
{
    private const int MIN_COURTROOM_SIZE = 10;

    public static bool HasCourtroom()
    {
        return GetPotentialCourtrooms().Any();
    }

    public static List<Room> GetPotentialCourtrooms()
    {
        var courtrooms = new List<Room>();
        foreach (var map in Find.Maps)
        {
            var judgesBenches = map.listerBuildings.allBuildingsColonist
                .Where(b => b.TryGetComp<Comp_JudgesBench>()?.isDesignatedAsJudgesBench == true);

            foreach (var bench in judgesBenches)
            {
                var room = bench.GetRoom();
                if (room != null && IsValidCourtroom(room))
                {
                    courtrooms.Add(room);
                }
            }
        }
        return courtrooms;
    }

    public static bool IsValidCourtroom(Room room)
    {
        if (room == null || room.OutdoorsForWork || room.PsychologicallyOutdoors)
            return false;

        if (room.CellCount < MIN_COURTROOM_SIZE)
            return false;

        // Must have sittable furniture
        bool hasFurniture = room.ContainedAndAdjacentThings
            .Any(t => t.def.building?.isSittable == true);

        return hasFurniture;
    }

    public static Room GetBestCourtroom()
    {
        return GetPotentialCourtrooms()
            .OrderByDescending(r => GetCourtroomQuality(r))
            .FirstOrDefault();
    }

    public static float GetCourtroomQuality(Room room)
    {
        float quality = 0f;

        // Size bonus
        quality += Math.Min(room.CellCount / 50f, 1.0f) * 20f; // Up to +20

        // Impressiveness
        quality += room.GetStat(RoomStatDefOf.Impressiveness) * 2f;

        // Seat count
        int seats = room.ContainedAndAdjacentThings
            .Count(t => t.def.building?.isSittable == true);
        quality += Math.Min(seats * 2f, 30f); // Up to +30

        return quality;
    }
}
```

### Courtroom Caching

To reduce performance impact:

```csharp
private static Dictionary<Map, (List<Room> courtrooms, int cacheTick)> courtroomCache
    = new Dictionary<Map, (List<Room>, int)>();

private const int CACHE_DURATION_TICKS = 2500; // ~1 minute

// Cache automatically invalidated on:
// - Building spawn/despawn
// - Save game load
```

---

## Mood Effects

### Defendant Mood

**Thoughts Applied** (from CRF outcomes):
| Outcome | Thought | Mood | Duration |
|---------|---------|------|----------|
| Excellent | LAO_HearingExcellent | +2 | 5 days |
| Standard | LAO_HearingStandard | +1 | 5 days |
| Partial | LAO_HearingPartial | 0 | 5 days |
| Poor | LAO_HearingPoor | -1 | 5 days |

**Will Impact**:
- Poor/Partial: -0.5 to -1.0 will (harder to suppress)
- Excellent/Standard: No will impact

**Suppression Bonus**:
- Excellent: +2% suppression
- Standard: +5% suppression
- Partial: +10% suppression
- Poor: +20% suppression

### Judge Mood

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

### Spectator Mood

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

---

## Integration with Other Systems

### With Debt System
Hearing outcome → Modifies debt → Affects enslavement duration

### With Punishment System
Convicted → Debt assigned → Enslaved → Works off debt → Released

### With Grace Period
Debt paid → Grace period starts → Auto-emancipation queued

### With Social System
Hearing quality → Colony morale → Affected by just/unjust outcomes

---

## Translation Keys

```xml
<!-- Hearing UI -->
<LAO_ScheduleHearing>Schedule Hearing</LAO_ScheduleHearing>
<LAO_NoCourtroom>No valid courtroom found. Build a courtroom with Judge's Bench and chairs.</LAO_NoCourtroom>
<LAO_CourtroomQuality>Courtroom Quality: {0}%</LAO_CourtroomQuality>

<!-- Outcomes -->
<LAO_HearingOutcomePoor>Poor Quality Hearing</LAO_HearingOutcomePoor>
<LAO_HearingOutcomePartial>Partial Quality Hearing</LAO_HearingOutcomePartial>
<LAO_HearingOutcomeStandard>Standard Quality Hearing</LAO_HearingOutcomeStandard>
<LAO_HearingOutcomeExcellent>Excellent Quality Hearing</LAO_HearingOutcomeExcellent>

<!-- Notifications -->
<LAO_HearingComplete>{0}'s hearing concluded: {1} outcome. Debt: {2} silver.</LAO_HearingComplete>
<LAO_DebtorEnslaved>{0} has been enslaved to work off {1} silver debt (est. {2} days).</LAO_DebtorEnslaved>
```

---

## DF Inspiration vs RimWorld Implementation

### Adapted from DF

**Trial Concept**: Public hearings where evidence presented
**Quality Matters**: Trial quality affects outcomes
**Social Consequences**: Colony mood affected by justice system

### RimWorld-Specific

**Ritual Integration**: Uses existing ritual framework
**Quality-Outcome Link**: Borrows from RimWorld ritual system
**Enslavement Path**: RimWorld-specific punishment (DF uses beatings/imprisonment)
**Debt System**: Economic punishment unique to this mod

---

## Future Enhancements

**Planned**:
- Jury voting system (currently cosmetic)
- Evidence presentation phase (show clues/witnesses)
- Victim impact statements
- Defense attorney role
- Appeal system for wrongful convictions
- Multiple hearings per case for serious crimes
- Public vs private hearings
- Hearing recordings for historical record

**Under Consideration**:
- Player-controlled verdict decisions
- Hearing mini-game (present arguments)
- Witness testimony cross-examination
- Judge skill affecting outcomes
- Corrupt judge events
- Hung jury outcomes (retry required)
