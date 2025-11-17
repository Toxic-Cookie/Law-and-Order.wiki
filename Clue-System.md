# Clue System

## Overview

The clue system spawns physical evidence at crime scenes that can be discovered and analyzed by colonists. Inspired by Anomaly DLC's entity study mechanics, clues use a progressive revelation system to gradually uncover information about crimes and perpetrators.

**Status**: Phase 6.1 Foundation complete, Phase 6.2+ expanding

## Related Pages
- [Crime Detection](Crime-Detection.md) - When clues are spawned
- [Evidence System](Evidence-System.md) - Clues as evidence type
- [Investigation System](Investigation-System.md) - Using clues in investigations

---

## Clue Types

### Physical Clue Categories

| Clue Type | Description | Reliability | Spawn Conditions |
|-----------|-------------|-------------|------------------|
| **BloodStain** | Blood at crime scene | High (0.8) | Violent crimes causing bleeding |
| **Footprint** | Shoe/foot impressions | Medium (0.6) | Soft ground, wet conditions |
| **ToolMark** | Damage pattern from weapon/tool | High (0.7) | Property destruction, forced entry |
| **DroppedItem** | Item left by perpetrator | Very High (0.9) | Hasty crimes, low intelligence |
| **FabricScrap** | Torn clothing fragment | Medium (0.6) | Struggle, combat |
| **FingerprintTrace** | Touch evidence | High (0.8) | Smooth surfaces (future) |
| **WitnessReport** | Verbal clue from interrogation | Variable | Interrogation success |

### Clue Thing Class

```csharp
public class CrimeSceneClue : Thing, IThingStudied
{
    // What crime does this clue relate to?
    public Crime linkedCrime;
    public Pawn linkedCriminal;     // Who left this clue?
    public CrimeType crimeType;

    // Clue properties
    public ClueType clueType;       // Blood, Footprint, Tool Mark, etc.
    public float clueQuality;       // 0-1, how revealing is this clue?
    public bool isPlanted;          // False evidence?
    public Pawn plantedBy;          // Who planted it?

    // Study/discovery system
    public int studyProgress;       // 0-100, progress toward full analysis
    public bool analyzed;           // Has this been fully studied?
    public List<ClueRevelation> revelations; // What does this reveal?

    // Visual and lifecycle
    public bool discovered;         // Has player found it yet?
    public int ticksToDecay;        // Clues fade over time
}
```

---

## Clue Generation

### Automatic Spawning

Clues spawn when crimes occur:

```csharp
public static class ClueGenerator
{
    public static void GenerateCluesForCrime(Crime crime, Pawn criminal, IntVec3 location, Map map)
    {
        // Intelligence determines if criminal leaves clues
        float clueLikelihood = 1.0f;

        var hiddenIdentity = criminal.TryGetComp<CompHiddenIdentity>();
        if (hiddenIdentity != null)
        {
            // Smart criminals leave fewer clues
            clueLikelihood -= hiddenIdentity.identity.intelligenceStat * 0.5f;
        }

        // Crime type affects clue count
        int numClues = GetClueCountForCrime(crime.crimeType);

        for (int i = 0; i < numClues; i++)
        {
            if (Rand.Chance(clueLikelihood))
            {
                SpawnClue(crime, criminal, location, map);
            }
        }
    }
}
```

### Clue Count by Crime Type

```csharp
private static int GetClueCountForCrime(CrimeType type)
{
    return type switch
    {
        CrimeType.Murder => Rand.RangeInclusive(2, 3), // Many clues
        CrimeType.Assault => Rand.RangeInclusive(1, 2), // Some clues
        CrimeType.Theft => Rand.RangeInclusive(1, 2),   // Some clues
        CrimeType.Vandalism => Rand.RangeInclusive(0, 1), // Few clues
        _ => Rand.RangeInclusive(1, 2) // Default
    };
}
```

### Clue Quality Calculation

```csharp
private static float CalculateClueQuality(Crime crime, Pawn criminal, IntVec3 loc, Map map)
{
    float quality = 0.5f; // Base

    // Lighting affects quality
    float light = map.glowGrid.GroundGlowAt(loc);
    quality += light * 0.2f; // +0.2 in full light

    // Hasty crimes leave better clues
    if (crime.wasWitnessed)
        quality += 0.2f; // Criminal rushed

    // Intelligence reduces clue quality
    var hiddenId = criminal.TryGetComp<CompHiddenIdentity>();
    if (hiddenId != null)
        quality -= hiddenId.identity.intelligenceStat * 0.3f; // Smart criminals cleaner

    return Mathf.Clamp01(quality);
}
```

---

## Clue Discovery

### Discovery Mechanics

Clues are visible Things on the map:
- Spawn at or near crime location
- Visible to all colonists who can see the cell
- Selectable and inspectable
- Show basic info until analyzed

### Clue Spawn Location

```csharp
private static IntVec3 FindClueSpawnLocation(IntVec3 crimeLocation, Map map)
{
    // Try to spawn at crime location
    if (crimeLocation.Standable(map))
        return crimeLocation;

    // Find nearby standable cell (within 3 cells)
    for (int radius = 1; radius <= 3; radius++)
    {
        if (CellFinder.TryFindRandomCellNear(
            crimeLocation, map, radius,
            (IntVec3 c) => c.Standable(map),
            out IntVec3 result))
        {
            return result;
        }
    }

    // Fallback to crime location even if not ideal
    return crimeLocation;
}
```

---

## Clue Analysis System

### Progressive Revelation

Clues reveal information gradually as they're studied:

| Study Progress | Revelation Level | Information Revealed |
|----------------|------------------|----------------------|
| 25% | Initial Analysis | Basic clue type, general description |
| 50% | Detailed Examination | Links to specific suspect (may be wrong!) |
| 100% | Complete Profile | Definitive identification (95%+ accurate) |

### ClueRevelation Structure

```csharp
public class ClueRevelation
{
    public float threshold;         // Study progress needed (0-1)
    public string label;            // "Blood Type Analysis"
    public string description;      // "The blood matches [Pawn]..."
    public float accuracyChance;    // Can be wrong!
    public Pawn pointsTo;           // Who does this implicate?
}
```

### Generating Revelations

```csharp
private static List<ClueRevelation> GenerateRevelations(CrimeSceneClue clue, Pawn criminal)
{
    var revelations = new List<ClueRevelation>();

    // Basic revelation at 25% study
    revelations.Add(new ClueRevelation
    {
        threshold = 0.25f,
        label = $"Initial {clue.clueType} Analysis",
        description = GetBasicDescription(clue.clueType),
        accuracyChance = 0.7f // 70% chance correct
    });

    // Intermediate at 50%
    revelations.Add(new ClueRevelation
    {
        threshold = 0.50f,
        label = $"Detailed {clue.clueType} Examination",
        description = GetDetailedDescription(clue.clueType, criminal),
        accuracyChance = 0.85f, // 85% chance correct
        pointsTo = criminal // May be wrong if planted or misanalyzed!
    });

    // Complete at 100%
    revelations.Add(new ClueRevelation
    {
        threshold = 1.0f,
        label = $"Complete {clue.clueType} Profile",
        description = GetCompleteDescription(clue.clueType, criminal),
        accuracyChance = clue.isPlanted ? 0.95f : 1.0f, // Still small chance of error
        pointsTo = clue.isPlanted ? clue.linkedCriminal : criminal // Real or framed
    });

    return revelations;
}
```

---

## Clue Study Job

### Work Giver

```csharp
public class WorkGiver_AnalyzeClue : WorkGiver_Scanner
{
    public override IEnumerable<Thing> PotentialWorkThingsGlobal(Pawn pawn)
    {
        // Find all undiscovered or unstudied clues
        return pawn.Map.listerThings.ThingsOfDef(ThingDefOf.CrimeSceneClue_Blood)
            .Cast<CrimeSceneClue>()
            .Where(c => !c.analyzed);
    }

    public override Job JobOnThing(Pawn pawn, Thing t, bool forced = false)
    {
        CrimeSceneClue clue = t as CrimeSceneClue;

        if (clue == null || clue.analyzed)
            return null;

        // Create study job
        return JobMaker.MakeJob(JobDefOf.AnalyzeCrimeClue, clue);
    }
}
```

### Job Driver

```csharp
public class JobDriver_AnalyzeClue : JobDriver
{
    private const int StudyDuration = 600; // 10 seconds base

    protected override IEnumerable<Toil> MakeNewToils()
    {
        this.FailOnDespawnedOrNull(TargetIndex.A);

        yield return Toils_Goto.GotoThing(TargetIndex.A, PathEndMode.Touch);

        Toil study = new Toil();
        study.tickAction = delegate()
        {
            CrimeSceneClue clue = (CrimeSceneClue)job.targetA.Thing;

            // Study progress based on intellectual skill
            int intellectSkill = pawn.skills.GetSkill(SkillDefOf.Intellectual).Level;
            float progressRate = 1f + (intellectSkill * 0.1f); // +10% per skill level

            clue.studyProgress += (int)progressRate;

            // Check for revelations
            CheckRevelations(clue, pawn);

            if (clue.studyProgress >= 100)
            {
                clue.analyzed = true;
                ReadyForNextToil();
            }
        };

        study.defaultCompleteMode = ToilCompleteMode.Never;
        study.WithProgressBar(TargetIndex.A, () =>
            ((CrimeSceneClue)job.targetA.Thing).studyProgress / 100f);
        study.PlaySustainerOrSound(SoundDefOf.AnalyzeClue);

        yield return study;
    }
}
```

---

## Clue Cooldown System

To prevent clue spam, crime scenes have cooldown timers:

```csharp
public class MapComponent_ClueSpawner : MapComponent
{
    private Dictionary<IntVec3, int> lastClueSpawnTick = new Dictionary<IntVec3, int>();
    private const int CLUE_COOLDOWN_TICKS = GenDate.TicksPerHour * 2; // 2 hours

    public bool CanSpawnClueAt(IntVec3 loc)
    {
        if (!lastClueSpawnTick.TryGetValue(loc, out int lastTick))
            return true; // Never spawned here

        int ticksSince = Find.TickManager.TicksGame - lastTick;
        return ticksSince >= CLUE_COOLDOWN_TICKS;
    }

    public void RecordClueSpawn(IntVec3 loc)
    {
        lastClueSpawnTick[loc] = Find.TickManager.TicksGame;
    }
}
```

---

## Clue Degradation

Clues don't last forever:

```csharp
public override void Tick()
{
    base.Tick();

    ticksToDecay--;
    if (ticksToDecay <= 0)
    {
        // Clue destroyed by environment
        Messages.Message(
            "ClueDecayed".Translate(this.Label),
            new LookTargets(this),
            MessageTypeDefOf.NeutralEvent
        );

        this.Destroy();
    }
}
```

### Decay Rates

| Environment | Decay Time |
|-------------|------------|
| Indoors, clean | 15 days |
| Indoors, dirty | 7 days |
| Outdoors, dry | 5 days |
| Outdoors, rain/snow | 2 days |
| Water/swamp | 1 day |

---

## Planted False Clues

Smart criminals plant false evidence:

```csharp
public static class EvidencePlanter
{
    public static void PlantFalseEvidence(Pawn infiltrator, Crime crime, Pawn scapegoat, IntVec3 location, Map map)
    {
        // Only intelligent criminals attempt this
        var hiddenId = infiltrator.TryGetComp<CompHiddenIdentity>();
        if (hiddenId == null || hiddenId.identity.intelligenceStat < 0.6f)
            return; // Too dumb to frame someone

        // Generate fake clue
        ClueType type = ClueGenerator.DetermineClueType(crime.crimeType);
        ThingDef clueDef = ClueGenerator.GetClueThingDef(type);
        CrimeSceneClue fakeClue = (CrimeSceneClue)ThingMaker.MakeThing(clueDef);

        // Point to scapegoat (NOT real criminal)
        fakeClue.linkedCrime = crime;
        fakeClue.linkedCriminal = scapegoat;  // WRONG!
        fakeClue.crimeType = crime.crimeType;
        fakeClue.clueType = type;
        fakeClue.isPlanted = true;
        fakeClue.plantedBy = infiltrator;

        // High quality fake (smart criminal)
        fakeClue.clueQuality = 0.8f + (hiddenId.identity.intelligenceStat * 0.2f);

        // Revelations point to scapegoat
        fakeClue.revelations = new List<ClueRevelation>
        {
            new ClueRevelation
            {
                threshold = 0.5f,
                label = $"{type} Analysis",
                description = $"Evidence matches {scapegoat.LabelShort}",
                accuracyChance = 0.9f, // Very convincing!
                pointsTo = scapegoat
            }
        };

        // Spawn fake evidence
        GenSpawn.Spawn(fakeClue, location, map);
    }
}
```

---

## Clue UI

### Inspection Window

When selecting a clue:

```
Blood Stain
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Type: Physical Evidence (Blood)
Quality: High (82%)
Age: 3 hours old

Analysis Progress: 65%
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Discoveries:
 ✓ Initial Blood Analysis (25%)
   - Type O Positive blood
 ✓ Detailed Examination (50%)
   - Blood matches colonist profile
   - Likely from: Marcus
 ○ Complete Profile (100%)
   - Not yet analyzed

Assigned: Dr. Sarah (Analyzing...)
```

### Study Progress Bar

Visual indicator shows analysis completion:
- 0-24%: Red (initial)
- 25-49%: Yellow (partial)
- 50-74%: Light blue (detailed)
- 75-100%: Green (complete)

---

## Integration with Other Systems

### With Crime Detection
Crime occurs → Clues spawn → Can be discovered → Analyzed → Links to perpetrator

### With Evidence System
Clues are physical evidence type → Contribute to case strength → Affect convictions

### With Investigation
Hidden crime → Clue discovered → Analysis reveals suspect → Crime becomes Suspected

### With False Accusation System
Infiltrator plants fake clue → Points to innocent → Frames scapegoat → Investigation may detect

---

## Settings and Tuning

### Mod Settings

```csharp
public class ClueSettings : ModSettings
{
    public int cluesPerCrimeMin = 1;        // Minimum clues per crime
    public int cluesPerCrimeMax = 3;        // Maximum clues per crime
    public float clueDecayDaysIndoors = 15f; // Days until indoor clues decay
    public float clueDecayDaysOutdoors = 5f; // Days until outdoor clues decay
    public int clueCooldownHours = 2;       // Hours between clue spawns per location

    public override void ExposeData()
    {
        Scribe_Values.Look(ref cluesPerCrimeMin, "cluesPerCrimeMin", 1);
        Scribe_Values.Look(ref cluesPerCrimeMax, "cluesPerCrimeMax", 3);
        Scribe_Values.Look(ref clueDecayDaysIndoors, "clueDecayDaysIndoors", 15f);
        Scribe_Values.Look(ref clueDecayDaysOutdoors, "clueDecayDaysOutdoors", 5f);
        Scribe_Values.Look(ref clueCooldownHours, "clueCooldownHours", 2);
    }
}
```

---

## Translation Keys

```xml
<!-- Clue Types -->
<LAO_ClueType_BloodStain>Blood Stain</LAO_ClueType_BloodStain>
<LAO_ClueType_Footprint>Footprint</LAO_ClueType_Footprint>
<LAO_ClueType_ToolMark>Tool Mark</LAO_ClueType_ToolMark>
<LAO_ClueType_DroppedItem>Dropped Item</LAO_ClueType_DroppedItem>
<LAO_ClueType_FabricScrap>Fabric Scrap</LAO_ClueType_FabricScrap>
<LAO_ClueType_FingerprintTrace>Fingerprint Trace</LAO_ClueType_FingerprintTrace>

<!-- Analysis -->
<LAO_ClueAnalysisInitial>Initial Analysis</LAO_ClueAnalysisInitial>
<LAO_ClueAnalysisDetailed>Detailed Examination</LAO_ClueAnalysisDetailed>
<LAO_ClueAnalysisComplete>Complete Profile</LAO_ClueAnalysisComplete>

<!-- Messages -->
<LAO_ClueRevelation>{0} discovered: {1} - {2}</LAO_ClueRevelation>
<LAO_ClueDecayed>Evidence degraded: {0} has decayed and been destroyed.</LAO_ClueDecayed>
<LAO_ClueLinkedToCrime>Clue linked to crime: {0}</LAO_ClueLinkedToCrime>
```

---

## Future Enhancements

**Planned**:
- More clue types (DNA samples, security footage frames)
- Contamination mechanics (clues degraded by traffic)
- Evidence collection job (bag and tag clues)
- Forensic lab building for faster/better analysis
- Clue preservation items (evidence bags, freezers)
- Chain of custody tracking

**Under Consideration**:
- Weather effects on outdoor clue decay
- Animal interference with clues
- False positive clues (environmental, not criminal)
- Clue quality affected by crime scene traffic
- Multi-stage clue analysis (preliminary, advanced, expert)
