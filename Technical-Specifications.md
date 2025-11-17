# Law and Order - Technical Specifications

**Version:** 1.0
**Last Updated:** 2025-11-16
**Target:** RimWorld 1.6
**Framework:** HugsLib + Harmony

---

## 1. Crime Visibility State System

### 1.1 CrimeVisibilityState Enum

```csharp
namespace LawAndOrder
{
    /// <summary>
    /// Represents the visibility state of a crime within the justice system.
    /// </summary>
    public enum CrimeVisibilityState
    {
        /// <summary>
        /// Crime occurred but remains undetected. Not visible in UI.
        /// Can be discovered through interrogation or investigation.
        /// </summary>
        Hidden = 0,

        /// <summary>
        /// Crime has been witnessed or confessed. Case opened.
        /// Visible in UI, pending conviction.
        /// </summary>
        Suspected = 1,

        /// <summary>
        /// Pawn found guilty. Punishment assigned.
        /// Visible in UI, case closed or punishment in progress.
        /// </summary>
        Convicted = 2
    }
}
```

**State Transition Rules:**
- `Hidden → Suspected`: Crime witnessed OR confession during interrogation
- `Suspected → Convicted`: Player convicts via UI OR auto-conviction (settings)
- **No backward transitions**: Once Suspected, cannot become Hidden
- **No skipping states**: Must progress through each state

### 1.2 Crime Class Specification

```csharp
public class Crime : IExposable
{
    // ===== Core Crime Data =====
    public Pawn perpetrator;           // Who committed the crime
    public CrimeType crimeType;        // Type of crime
    public int tickCommitted;          // When it happened
    public IntVec3 location;           // Where it happened
    public Map map;                    // Map reference
    public Pawn victim;                // Victim (null for victimless crimes)
    public Thing targetThing;          // Target object (for theft/vandalism)
    public float damageDealt;          // Physical damage amount
    public string damageType;          // Type of damage (Bullet, Cut, etc.)

    // ===== Visibility & State =====
    public CrimeVisibilityState state = CrimeVisibilityState.Hidden;
    public int stateChangeTickLast;    // When state last changed

    // ===== Evidence & Detection =====
    public List<Pawn> witnesses = new List<Pawn>();
    public float evidenceStrength;     // 0.0 to 1.0
    public bool wasConfessed;          // Revealed via interrogation
    public bool wasInvestigated;       // Discovered through investigation

    // ===== Case Association =====
    public CriminalCase associatedCase;

    // ===== Conviction Data =====
    public Punishment assignedPunishment;
    public int convictionTick;
    public bool isFalseConviction;     // Wrongly accused

    // ===== Investigation State =====
    public bool canBeInvestigated = true;
    public bool isColdCase = false;

    // ===== Methods =====
    public void TransitionToSuspected(List<Pawn> newWitnesses = null);
    public void TransitionToConvicted(Punishment punishment, bool falseConviction = false);
    public bool IsVisibleInUI();
    public string GetStateLabel();
    public void ExposeData();
}
```

**Field Specifications:**

| Field | Type | Required | Default | Notes |
|-------|------|----------|---------|-------|
| perpetrator | Pawn | Yes | null | Can be wrong pawn (false accusation) |
| crimeType | CrimeType | Yes | Unknown | Must be valid enum value |
| tickCommitted | int | Yes | 0 | Game tick when crime occurred |
| location | IntVec3 | Yes | IntVec3.Invalid | Crime scene location |
| map | Map | Yes | null | Map where crime occurred |
| victim | Pawn | No | null | Null for victimless crimes |
| state | CrimeVisibilityState | Yes | Hidden | Initial state always Hidden |
| witnesses | List<Pawn> | Yes | empty | Empty if no witnesses |
| evidenceStrength | float | Yes | 0.0 | Range: 0.0 - 1.0 |

---

## 2. Criminal Case System

### 2.1 CriminalCase Class Specification

```csharp
public class CriminalCase : IExposable
{
    public int caseId;                 // Unique identifier
    public Pawn accused;               // The accused pawn
    public CaseStatus status;          // Open/UnderInvestigation/InTrial/Closed
    public List<Crime> crimes;         // All crimes in this case
    public int openedTick;             // When case opened
    public int closedTick;             // When case closed (0 if open)

    // Methods
    public void AddCrime(Crime crime);
    public void OnCrimeConvicted(Crime crime);
    public void CloseCase();
    public string GetSummary();
    public void ExposeData();

    // Static
    public static CriminalCase GetOrCreateCase(Pawn pawn);
}

public enum CaseStatus
{
    Open,              // Case active, crimes being investigated
    UnderInvestigation, // Active investigation in progress
    InTrial,           // Case in trial phase (future feature)
    Closed             // Case concluded (convicted or dismissed)
}
```

**Case Management Rules:**
- **One case per pawn**: Cannot have multiple open cases
- **Amendment**: New crimes added to existing open case
- **Closure**: Case closes when all crimes convicted OR dismissed
- **Reopening**: Not supported (create new case instead)

### 2.2 Case ID Generation

```csharp
// Handled by WorldComponent_JusticeManager
private int nextCaseId = 1;

public int GetNextCaseId()
{
    return nextCaseId++;
}
```

**ID Specifications:**
- Sequential integers starting at 1
- Unique across all saves
- Never reset (even after case deletion)
- Used for UI display and logging

---

## 3. Fog of War Integration

### 3.1 Witness Detection

**File:** `Utils/FogOfWarUtils.cs`

**Core Method:**
```csharp
public static List<Pawn> GetWitnessesAtLocation(IntVec3 location, Map map)
{
    var witnesses = new List<Pawn>();
    var fogComp = map.GetComponent<MapComponentSeenFog>();

    if (fogComp == null)
    {
        // Fallback: use all nearby colonists
        return GetNearbyColonists(location, map, radius: 20f);
    }

    foreach (var colonist in map.mapPawns.FreeColonistsSpawned)
    {
        // Skip perpetrator
        // Check sight capacity
        // Check FoW visibility
        // Check distance within sight range

        if (AllChecksPass)
            witnesses.Add(colonist);
    }

    return witnesses;
}
```

**Witness Detection Criteria:**
1. **Faction Check**: Must be player faction colonist
2. **Sight Capacity**: Must have > 0% sight
3. **FoW Visibility**: Location must be visible to player faction
4. **Distance Check**: Within pawn's calculated sight range
5. **Line of Sight**: No obstructions (handled by FoW)

### 3.2 Sight Range Calculation

```csharp
public static float GetPawnSightRange(Pawn pawn, Map map)
{
    var watcher = pawn.TryGetComp<CompFieldOfViewWatcher>();
    if (watcher == null)
        return 20f; // Fallback default

    return watcher.CalcPawnSightRange(
        pawn.Position,
        shouldCompareWithTargetsPos: false,
        shouldShowInvisibility: false
    );
}
```

**Sight Range Factors:**
- Base sight capacity (health stat)
- Light level at pawn position
- Weather conditions (fog, rain)
- Time of day (darkness)
- FoW comp calculations

### 3.3 Evidence Strength Formula

```csharp
public static float CalculateEvidenceStrength(
    IntVec3 location,
    Map map,
    List<Pawn> witnesses)
{
    if (witnesses.Count == 0)
        return 0f;

    float strength = 0f;

    // Base strength from witness count (max 0.6)
    strength += Mathf.Min(witnesses.Count * 0.2f, 0.6f);

    // Bonus for multiple corroborating witnesses
    if (witnesses.Count >= 3)
        strength += 0.2f;

    // Penalty for darkness
    float light = map.glowGrid.GroundGlowAt(location);
    if (light < 0.3f)
        strength *= 0.5f;

    // Bonus for caught red-handed (within 3 cells)
    bool caughtClose = witnesses.Any(w => w.Position.InHorDistOf(location, 3f));
    if (caughtClose)
        strength += 0.3f;

    return Mathf.Clamp01(strength);
}
```

**Evidence Strength Bands:**
- **0.0 - 0.3**: Weak evidence (single distant witness)
- **0.3 - 0.7**: Moderate evidence (multiple witnesses or close witness)
- **0.7 - 1.0**: Strong evidence (caught red-handed, multiple close witnesses)

---

## 4. Investigation System

### 4.1 Interrogation Mechanics

**File:** `Investigation/InterrogationSystem.cs`

**Core Formula:**
```csharp
float confessionChance = BASE_CHANCE
    + (interrogatorSocial - suspectSocial) * SKILL_MODIFIER
    + relationshipModifier
    + roomQualityModifier
    + mentalStateModifier;
```

**Parameter Specifications:**

| Parameter | Value | Notes |
|-----------|-------|-------|
| BASE_CHANCE | 0.5 (50%) | Baseline confession rate |
| SKILL_MODIFIER | 0.05 per level | Social skill difference |
| Relationship modifier | -0.2 to +0.2 | Opinion-based |
| Room quality modifier | 0.0 to +0.15 | Interrogation room bonus |
| Mental state modifier | -0.3 to +0.3 | Affects reliability |

**Confession Results:**
- **Success**: Random Hidden crime revealed, transitions to Suspected
- **Failure**: No confession, cooldown applied
- **Evidence Boost**: Confessed crimes get 70%+ evidence strength
- **False Confession**: 5% chance if suspect has grudge against someone

### 4.2 Evidence System

**Evidence Types:**
```csharp
public enum EvidenceType
{
    Testimonial,    // Witness statements
    Physical,       // Blood, items, fingerprints
    Circumstantial, // Presence, motive, opportunity
    Confessional    // Interrogation results
}

public class Evidence : IExposable
{
    public EvidenceType type;
    public string description;
    public float reliability;      // 0.0 - 1.0
    public Pawn source;           // Who provided evidence
    public IntVec3 location;      // Where found
    public Thing physicalEvidence; // Object (if applicable)
}
```

**Physical Evidence - Crime Scene Clues:**
```csharp
public class CrimeSceneClue : Thing
{
    public Crime linkedCrime;
    public float discoveryDifficulty; // 0.0 - 1.0
    public int ticksUntilDecay;
    public bool wasAnalyzed;
    public List<Pawn> potentialSuspects;
}
```

**Clue Spawning:**
- 30% chance per crime with no witnesses
- Spawns at crime scene location
- Decays over time (3-7 days)
- Requires investigation job to discover
- Analysis reveals suspects (may include false leads)

---

## 5. Punishment System

### 5.1 Punishment Base Class

```csharp
public abstract class Punishment : IExposable
{
    public PunishmentType type;
    public Pawn targetPawn;
    public int startTick;
    public PunishmentStatus status;

    public abstract void Execute();
    public abstract void Complete();
    public abstract string GetDescription();
    public abstract void ExposeData();
}

public enum PunishmentType
{
    Imprisonment,
    Beating,
    Execution,
    Fine,
    Exile
}

public enum PunishmentStatus
{
    Pending,    // Assigned but not started
    Active,     // Currently being executed
    Completed,  // Finished
    Cancelled   // Stopped early
}
```

### 5.2 Imprisonment Specification

```csharp
public class Punishment_Imprisonment : Punishment
{
    public int durationDays;
    public int ticksRemaining;

    public override void Execute()
    {
        // 1. Assign prisoner status
        // 2. Force into prison cell
        // 3. Start duration countdown
        // 4. Apply "Imprisoned for crime" thought
    }
}
```

**Imprisonment Parameters:**

| Crime Severity | Duration | Notes |
|----------------|----------|-------|
| Minor | 1-3 days | Assault, vandalism |
| Moderate | 3-10 days | Theft, serious assault |
| Severe | 10-30 days | Arson, attempted murder |
| Extreme | 30+ days | Serial crimes |

### 5.3 Beating Specification

```csharp
public class Punishment_Beating : Punishment
{
    public int beatingSeverity; // 1-5
    public Pawn executioner;

    public override void Execute()
    {
        // 1. Assign guard as executioner
        // 2. Create JobDriver_AdministerBeating
        // 3. Deal damage (blunt, non-lethal)
        // 4. Apply pain and injuries
        // 5. Apply social thoughts
    }
}
```

**Beating Damage:**
```
Light (1): 5-10 damage, bruises
Moderate (2): 10-15 damage, possible fractures
Heavy (3): 15-20 damage, likely fractures
Severe (4): 20-30 damage, severe injuries
Brutal (5): 30-40 damage, life-threatening
```

**Safety Checks:**
- Stop if downed
- Stop if health < 30%
- Never target vital organs
- Automatic rescue after completion

### 5.4 Execution Specification

```csharp
public class Punishment_Execution : Punishment
{
    public int scheduledTick;     // Future execution time
    public ExecutionMethod method;
    public Pawn executioner;

    public override void Execute()
    {
        // 1. Schedule execution (1-3 days delay)
        // 2. Apply "Awaiting execution" thought
        // 3. Assign executioner
        // 4. Create execution job
        // 5. Kill pawn
        // 6. Apply witness thoughts
    }
}

public enum ExecutionMethod
{
    Shooting,  // Quick, clean
    Melee,     // Barbaric
    Organ,     // Extract organs then kill
}
```

### 5.5 Fine Specification

```csharp
public class Punishment_Fine : Punishment
{
    public int amountOwed;
    public int amountPaid;

    public override void Execute()
    {
        // 1. Apply Hediff_Fine to pawn
        // 2. Deduct silver from colony
        // 3. If can't pay: imprisonment as alternative
        // 4. Track payment over time
    }
}
```

**Fine Amounts:**
- Based on crime severity and colony wealth
- Typically 2-3x property damage value
- Minimum: 50 silver
- Maximum: 5,000 silver
- Payment period: 30 days

---

## 6. Social Impact System

### 6.1 Mood Effects

**Thought Definitions:**

```xml
<ThoughtDef>
  <defName>WitnessedJustice</defName>
  <stages>
    <li>
      <label>justice served</label>
      <baseMoodEffect>5</baseMoodEffect>
      <description>Saw a criminal get what they deserved.</description>
    </li>
  </stages>
</ThoughtDef>

<ThoughtDef>
  <defName>WitnessedHarshPunishment</defName>
  <stages>
    <li>
      <label>harsh punishment witnessed</label>
      <baseMoodEffect>-8</baseMoodEffect>
      <description>Witnessed a brutal punishment. Was that necessary?</description>
    </li>
  </stages>
</ThoughtDef>

<ThoughtDef>
  <defName>ConvictedCriminal</defName>
  <stages>
    <li>
      <label>convicted of crime</label>
      <baseMoodEffect>-15</baseMoodEffect>
      <description>I've been found guilty. My reputation is ruined.</description>
    </li>
  </stages>
</ThoughtDef>
```

### 6.2 Opinion Modifiers

**Crime Victim → Perpetrator:**
```csharp
opinionModifier = -40 to -80 (based on severity)
duration = permanent
stackable = yes
```

**Witness → Perpetrator:**
```csharp
opinionModifier = -10 to -30 (based on severity)
duration = 30-60 days
stackable = yes (up to -50 total)
```

**Friend of Victim → Perpetrator:**
```csharp
opinionModifier = -20 to -40
duration = 60 days
stackable = yes
```

**False Accusation:**
```csharp
// Innocent → False Accuser
opinionModifier = -60 (permanent)

// Colony → False Accuser
opinionModifier = -30 (60 days)
```

---

## 7. Infiltration System (Phase 6+)

### 7.1 Hidden Identity

```csharp
public class CompHiddenIdentity : ThingComp
{
    public HiddenIdentity hiddenIdentity;
    public bool identityRevealed;
    public int ticksUntilCanPlantEvidence;
}

public class HiddenIdentity : IExposable
{
    public string coverName;
    public Backstory coverBackstory;
    public Faction trueFaction;
    public List<Pawn> targetsToFrame;
    public int suspicionLevel;      // 0-100
}
```

**Infiltrator Mechanics:**
- Appears as normal colonist
- Can commit crimes under false identity
- Can plant false evidence
- Investigation can reveal true identity
- Suspicion level increases with contradictions

### 7.2 Evidence Planting

```csharp
public class EvidencePlanter
{
    public static void PlantFalseEvidence(
        Pawn infiltrator,
        Crime realCrime,
        Pawn scapegoat)
    {
        // 1. Create false crime with scapegoat as perpetrator
        // 2. Set fabricated witnesses
        // 3. Plant physical evidence at scapegoat's location
        // 4. Transition to Suspected
        // 5. Investigation can reveal inconsistencies
    }
}
```

---

## 8. Performance Specifications

### 8.1 Tick Performance

**Critical Paths:**

| Operation | Frequency | Max Time | Notes |
|-----------|-----------|----------|-------|
| Witness detection | Per crime | 50ms | Cached during detection |
| UI rendering | Per frame | 16ms | 60 FPS target |
| Case queries | On UI open | 10ms | Indexed lookups |
| Trespassing checks | Every 60 ticks | 5ms | Throttled updates |

### 8.2 Memory Usage

**Memory Budgets:**

| Component | Per Instance | Max Instances | Total Budget |
|-----------|--------------|---------------|--------------|
| Crime | ~500 bytes | 1000 | ~500 KB |
| Case | ~200 bytes | 50 | ~10 KB |
| Evidence | ~300 bytes | 200 | ~60 KB |
| Punishment | ~150 bytes | 50 | ~8 KB |
| **Total** | | | **~600 KB** |

### 8.3 Save File Optimization

**Compression Strategies:**
- Archive crimes older than 60 days
- Compress archived crimes to summaries
- Remove witnesses after 30 days
- Clean up dead pawn references
- Lazy-load evidence objects

**Target Save Size:**
- < 100 KB for typical colony (10 pawns, 100 crimes)
- < 500 KB for large colony (20 pawns, 1000 crimes)

---

## 9. Compatibility Specifications

### 9.1 Required Dependencies

```xml
<modDependencies>
  <li>
    <packageId>UnlimitedHugs.HugsLib</packageId>
    <displayName>HugsLib</displayName>
  </li>
  <li>
    <packageId>xandvs.realfow</packageId>
    <displayName>Real Fog of War</displayName>
  </li>
</modDependencies>
```

### 9.2 Optional Dependencies

```xml
<loadAfter>
  <li>Ludeon.RimWorld.Ideology</li>
  <li>Ludeon.RimWorld.Royalty</li>
</loadAfter>
```

### 9.3 Known Incompatibilities

- **Prison Labor**: May conflict with imprisonment system
- **Psychology**: Social system conflicts possible
- **Alternative Justice Mods**: Definite conflicts

---

## 10. Testing Specifications

### 10.1 Unit Test Coverage

Required test coverage:
- Crime state transitions: 100%
- Evidence calculation: 100%
- Case management: 100%
- Save/load: 100%
- Witness detection: 95%

### 10.2 Integration Test Scenarios

1. **Full Crime Lifecycle**
   - Crime committed → witnesses → Suspected → conviction → punishment

2. **Investigation Flow**
   - Hidden crime → interrogation → confession → Suspected → conviction

3. **False Accusation**
   - Infiltrator plants evidence → innocent Suspected → investigation reveals truth

4. **Tantrum Spiral**
   - Harsh punishment → stress → tantrum → new crime → repeat

### 10.3 Performance Benchmarks

**Target Benchmarks:**
- 100 crimes tracked: < 1ms per tick
- 1000 crimes tracked: < 5ms per tick
- UI with 50 cases: 60 FPS
- Save/load time: < 2 seconds

---

## 11. API Reference

### 11.1 Public APIs

```csharp
// Recording crimes
CrimeUtils.RecordCrime(
    Pawn perpetrator,
    CrimeType type,
    IntVec3 location,
    Map map,
    Pawn victim = null,
    Thing target = null,
    float damage = 0f,
    string damageType = null
);

// Querying crimes
Hediff_Crimes record = pawn.GetCrimeRecord();
List<Crime> crimes = record.GetCrimesByState(CrimeVisibilityState.Suspected);

// Case management
CriminalCase case = CriminalCase.GetOrCreateCase(pawn);
case.AddCrime(crime);
case.CloseCase();

// Witness detection
List<Pawn> witnesses = FogOfWarUtils.GetWitnessesAtLocation(location, map);
float evidence = FogOfWarUtils.CalculateEvidenceStrength(location, map, witnesses);

// Punishment
Punishment punishment = new Punishment_Imprisonment {
    durationDays = 5
};
crime.TransitionToConvicted(punishment);
```

---

## 12. Versioning & Changelog

### 12.1 Version Scheme

**Format:** `MAJOR.MINOR.PATCH`

- **MAJOR**: Breaking changes, save incompatibility
- **MINOR**: New features, backwards compatible
- **PATCH**: Bug fixes, balance tweaks

### 12.2 Save Compatibility

**Compatibility Promise:**
- Minor versions: Save compatible
- Patch versions: Save compatible
- Major versions: May require new save

**Migration Strategy:**
- Provide upgrade path when possible
- Document breaking changes clearly
- Recommend new save for major versions

---

**End of Technical Specifications**

*For implementation details, see:*
- `Architecture-Overview.md` - System architecture
- `Code-Patterns.md` - Common coding patterns
- `Development-Setup.md` - Build environment setup
