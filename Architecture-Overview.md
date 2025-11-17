# Law and Order - Architecture Overview

**Last Updated:** 2025-11-16
**Target RimWorld Version:** 1.6
**Mod Framework:** HugsLib + Harmony

---

## Executive Summary

Law and Order is a Dwarf Fortress-inspired crime and justice system mod that transforms RimWorld's simple social mechanics into a complex, emergent narrative system with imperfect information, investigation gameplay, and genuine consequences.

### Core Architecture Principles

1. **State-Based Crime Tracking**: Three-state system (Hidden → Suspected → Convicted)
2. **Fog of War Integration**: Required dependency for witness detection
3. **Modular Design**: Separate systems for crimes, investigation, punishment, and infiltration
4. **Component-Based**: Extensive use of RimWorld's component system for extensibility
5. **Save-Safe**: All data structures implement proper save/load via IExposable

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Law and Order Mod                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────┐   │
│  │   Crime     │  │ Investigation │  │   Punishment    │   │
│  │  Detection  │→ │   System      │→ │     System      │   │
│  └─────────────┘  └──────────────┘  └─────────────────┘   │
│         ↓                ↓                    ↓             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │          WorldComponent_JusticeManager               │   │
│  │   (Global case registry, crime tracking, state)     │   │
│  └─────────────────────────────────────────────────────┘   │
│         ↓                                    ↓              │
│  ┌──────────────┐                  ┌──────────────────┐    │
│  │  Fog of War  │                  │  UI System       │    │
│  │  Integration │                  │  (Justice Tab)   │    │
│  └──────────────┘                  └──────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Core Systems

### 1. Crime Tracking System

**Location:** `Hediffs/Hediff_Crimes.cs`, `Justice/CriminalCase.cs`

**Purpose:** Tracks all criminal acts with three visibility states

**Components:**
- **Hediff_Crimes**: Attached to every pawn, stores crime history
- **CrimeVisibilityState**: Enum (Hidden, Suspected, Convicted)
- **CriminalCase**: Manages prosecution of suspected criminals
- **Crime Data**: Perpetrator, victim, witnesses, evidence, timestamps

**Key Features:**
- All crimes are ALWAYS tracked internally (even if Hidden)
- Visibility state determines UI presentation
- Case management ensures one case per pawn
- State transitions are one-way (Hidden → Suspected → Convicted)

```
Crime Lifecycle:
┌────────┐ witnesses ┌───────────┐ conviction ┌───────────┐
│ Hidden │─────────→ │ Suspected │──────────→ │ Convicted │
└────────┘           └───────────┘            └───────────┘
     │                     │                        │
     └─ Not visible       └─ Open case             └─ Punishment
        in UI               visible in UI            visible in UI
```

### 2. Fog of War Integration

**Location:** `Utils/FogOfWarUtils.cs`

**Purpose:** Detect witnesses using Real Fog of War mod

**Features:**
- Line of sight checking via FoW component
- Distance-based witness detection
- Light level modifiers (darkness reduces detection)
- Weather effects on visibility
- Sight capacity checking (blind pawns can't witness)
- "Caught red-handed" detection (very close witnesses)

**Evidence Strength Calculation:**
```csharp
Base (0.2 per witness, max 0.6)
+ Multiple witnesses bonus (0.2)
+ Caught red-handed (0.3)
- Darkness penalty (×0.5)
- Weather penalty
= Evidence Strength (0.0 - 1.0)
```

### 3. Investigation System

**Location:** `Investigation/` directory

**Purpose:** Reveal Hidden crimes and build cases

**Components:**
- **InterrogationSystem**: Skill-based confessions
- **JobDriver_InvestigateCase**: Assign wardens to investigate
- **WorkGiver_Warden_InvestigateCase**: Work prioritization
- **Evidence**: Physical clues, testimonies, circumstances
- **CrimeSceneClue**: Discoverable objects at crime scenes
- **Comp_InterrogationChair/Table**: Specialized furniture

**Interrogation Flow:**
```
1. Warden gets investigation job
2. Suspect escorted to interrogation room
3. Social skill check performed
4. Success → Crime revealed (Hidden → Suspected)
5. Failure → No confession
6. Results logged and displayed to player
```

### 4. Punishment System

**Location:** `Justice/Punishment.cs`, `Jobs/JobDriver_*.cs`

**Purpose:** Execute convictions with consequences

**Punishment Types:**
- **Imprisonment**: Duration-based detention
- **Beating**: Immediate physical punishment
- **Execution**: Death penalty
- **Fine**: Silver payment (Hediff_Fine)
- **Exile**: Banishment from colony

**Social Impact:**
- Victim satisfaction thoughts
- Witness moral reactions
- Colony-wide mood effects
- Relationship opinion modifiers
- Potential tantrum spirals

### 5. Contraband System

**Location:** `Contraband/` directory

**Purpose:** Independent feature for banned items

**Features:**
- Ideology-based contraband definitions
- Automatic detection when items created/acquired
- Possession as criminal offense
- Market value penalties for banned goods
- Hypoc risy detection (banning items while possessing them)

**Integration:**
- Contraband possession can be Hidden/Suspected/Convicted
- Uses same crime state system
- Fully independent from other crime types

### 6. Infiltration System (Phase 6+)

**Location:** `Infiltration/` directory

**Purpose:** Hidden identities and false accusations

**Components:**
- **CompHiddenIdentity**: Secret pawn identities
- **HiddenIdentity**: Stores alternate identity data
- **EvidencePlanter**: Frame innocent pawns
- **ClueRevelation**: Discover infiltrator identities

**Features:**
- Infiltrators can commit crimes under false identity
- Plant false evidence to frame others
- Investigation can reveal true identity
- Creates false accusation narratives

---

## Data Structures

### Hediff_Crimes (Pawn Component)

```csharp
public class Hediff_Crimes : HediffWithComps
{
    public List<Crime> crimes;            // All crimes committed by pawn
    public List<CrimeSummary> archived;   // Old crimes (compressed)

    // Query methods
    public List<Crime> GetCrimesByState(CrimeVisibilityState state);
    public List<Crime> GetVisibleCrimes(); // Suspected + Convicted
    public List<Crime> GetHiddenCrimes();  // Dev mode only
}
```

### Crime Class

```csharp
public class Crime : IExposable
{
    // Core data
    public CrimeType crimeType;
    public Pawn perpetrator;
    public Pawn victim;
    public Thing targetThing;
    public IntVec3 location;
    public int tickCommitted;

    // State tracking
    public CrimeVisibilityState state;
    public List<Pawn> witnesses;
    public float evidenceStrength;
    public bool wasConfessed;

    // Case linkage
    public CriminalCase associatedCase;

    // Conviction data
    public Punishment assignedPunishment;
    public int convictionTick;
    public bool isFalseConviction;

    // Methods
    public void TransitionToSuspected(List<Pawn> witnesses);
    public void TransitionToConvicted(Punishment punishment);
    public bool IsVisibleInUI();
}
```

### CriminalCase Class

```csharp
public class CriminalCase : IExposable
{
    public int caseId;                    // Unique identifier
    public Pawn accused;                  // Defendant
    public CaseStatus status;             // Open/Closed
    public List<Crime> crimes;            // All crimes in case
    public int openedTick;
    public int closedTick;

    // Methods
    public void AddCrime(Crime crime);           // Amendment
    public void OnCrimeConvicted(Crime crime);   // Update status
    public void CloseCase();
    public static CriminalCase GetOrCreateCase(Pawn pawn);
}
```

### WorldComponent_JusticeManager

```csharp
public class WorldComponent_JusticeManager : WorldComponent
{
    private List<CrimeInstance> allCrimes;
    private List<CriminalCase> allCases;
    private int nextCaseId;

    // Registry methods
    public void RegisterCrime(Crime crime);
    public void RegisterCase(CriminalCase case);

    // Query methods
    public CriminalCase GetActiveCase(Pawn pawn);
    public List<CriminalCase> GetOpenCases();
    public List<CriminalCase> GetConvictedCases();
    public List<Crime> GetVisibleCrimes();
}
```

---

## Component System

### Pawn Components

**CompCrimeRecord** (via Hediff_Crimes)
- Attached to all pawns
- Stores crime history
- Provides query methods
- Handles state transitions

### Map Components

**MapComponent_EvidenceManager**
- Tracks physical evidence on map
- Manages crime scene clues
- Handles evidence discovery
- Cleans up old evidence

**MapComponent_TrespassingTracker**
- Detects when hostile pawns enter home area
- Records trespassing crimes
- Prevents spam with HashSet tracking
- Performance: 60-tick interval checks

**MapComponent_ToxicGasTracker**
- Tracks toxic gas grenade throwers
- Associates gas cells with instigator
- Auto-cleans old tracking data
- Used for attributing toxic damage

### World Components

**WorldComponent_JusticeManager**
- Global crime and case registry
- Case ID generation
- Query interface for UI
- Central coordination point

**WorldComponent_ContrabandManager**
- Manages contraband definitions
- Ideology integration
- Market value penalties
- Category hierarchy

**WorldComponent_PunishmentManager**
- Tracks active punishments
- Handles punishment completion
- Manages punishment queues
- Social impact tracking

---

## Harmony Patching

### Crime Detection Patches

**File:** `Patches/CrimeDetectionPatches.cs`

**Patches:**
```csharp
// Assault detection
TakeDamage_Patch → Detects damage to colonists

// Murder detection
Kill_Patch → Detects death events

// Property damage
Destroy_Patch → Detects building destruction

// Theft detection
EquipmentAdded_Patch → Detects item theft
```

**Pattern:**
```csharp
[HarmonyPostfix]
[HarmonyPatch(typeof(TargetClass), "TargetMethod")]
static void OnEventHappened(TargetClass __instance)
{
    // 1. Extract crime data (who, what, where)
    // 2. Call CrimeUtils.RecordCrime()
    // 3. Automatic witness detection via FoW
    // 4. State assignment (Hidden vs Suspected)
    // 5. Case creation if Suspected
}
```

### Contraband Patches

**File:** `Patches/ContrabandDetection_Patch.cs`, etc.

- Item creation detection
- Production monitoring
- Burning/destruction tracking
- Raider contraband spawning

---

## UI Architecture

### MainTabWindow_Justice

**Location:** `UI/MainTabWindow_Justice.cs`

**Structure:**
```
┌────────────────────────────────────┐
│  [Open Cases] [Convictions] [Settings]
├────────────────────────────────────┤
│                                    │
│  ┌──────────────────────────────┐ │
│  │ Case #1: RaiderName          │ │
│  │ - Assault (3 witnesses)      │ │
│  │ - Theft (caught red-handed)  │ │
│  │ [Convict] [Dismiss]          │ │
│  └──────────────────────────────┘ │
│                                    │
│  ┌──────────────────────────────┐ │
│  │ Case #2: ColonistName        │ │
│  │ - Vandalism (1 witness)      │ │
│  │ [Investigate] [Dismiss]      │ │
│  └──────────────────────────────┘ │
│                                    │
└────────────────────────────────────┘
```

**Features:**
- Tab-based navigation
- Case list with scrolling
- Crime details per case
- Action buttons (Convict, Dismiss, Investigate)
- Evidence strength visualization
- Witness lists
- Tooltips for detailed information

### ITab_Pawn_Judiciary

**Location:** `UI/ITab_Pawn_Judiciary.cs`

**Purpose:** Per-pawn crime history in inspect pane

**Displays:**
- All visible crimes (Suspected + Convicted)
- Crime state labels ([SUSPECTED], [CONVICTED])
- Evidence strength
- Witness count
- Punishment status
- Case number links

---

## Extension Methods

```csharp
// PawnExtensions
public static Hediff_Crimes GetCrimeRecord(this Pawn pawn);
public static bool HasActiveCase(this Pawn pawn);
public static bool IsUnderInvestigation(this Pawn pawn);

// ThingExtensions
public static bool IsContraband(this Thing thing);
public static float GetContrabandPenalty(this Thing thing);
```

---

## Save/Load Architecture

### IExposable Implementation

All data classes implement `IExposable`:

```csharp
public void ExposeData()
{
    // Value types
    Scribe_Values.Look(ref crimeType, "crimeType");
    Scribe_Values.Look(ref tickCommitted, "tickCommitted");

    // References
    Scribe_References.Look(ref perpetrator, "perpetrator");
    Scribe_References.Look(ref victim, "victim");

    // Collections
    Scribe_Collections.Look(ref witnesses, "witnesses", LookMode.Reference);

    // Deep objects
    Scribe_Deep.Look(ref assignedPunishment, "assignedPunishment");
}
```

### Save Optimization

- **Archival System**: Old crimes compressed to summaries
- **Reference Tracking**: Pawns/things by reference, not deep copy
- **Lazy Loading**: Evidence loaded on demand
- **Cleanup**: Dead pawn crimes archived after death

---

## Performance Considerations

### Bottlenecks

1. **Witness Detection**: Checked per crime (expensive with FoW)
2. **UI Rendering**: Large crime lists can slow UI
3. **Save File Size**: Many crimes = large saves
4. **Case Queries**: Frequent lookups need caching

### Optimizations

1. **Caching**: Witness lists cached during detection
2. **Throttling**: Trespassing checks every 60 ticks
3. **Archival**: Old crimes compressed
4. **Indexing**: Case lookup by pawn ID
5. **Lazy Rendering**: UI virtualization for long lists

---

## Dependencies

### Required

- **RimWorld 1.6**: Base game
- **HugsLib**: Mod framework
- **Harmony**: Patching library
- **Real Fog of War**: Witness detection (HARD REQUIREMENT)

### Optional

- **Ideology DLC**: Ideology integration features
- **Royalty DLC**: Noble victim modifiers

### Incompatibilities

- Mods that override social/mood systems
- Alternative justice mods (conflicts likely)
- Mods that modify damage detection

---

## Extension Points

### Adding New Crime Types

1. Define `CrimeType` enum value
2. Add localization key
3. Create detection patch
4. Add UI display logic
5. Define punishment recommendations

### Adding New Punishments

1. Create `PunishmentDef` XML
2. Implement `Punishment` subclass
3. Create `JobDriver` if needed
4. Add social impact thoughts
5. Register in punishment system

### Custom Evidence Types

1. Extend `Evidence` class
2. Implement discovery logic
3. Add UI presentation
4. Integrate with investigation system

---

## Common Patterns

### Recording a Crime

```csharp
CrimeUtils.RecordCrime(
    perpetrator: pawn,
    crimeType: CrimeType.Assault,
    location: pawn.Position,
    map: pawn.Map,
    victim: target,
    damageDealt: damage,
    damageType: "Bullet"
);
// Automatic FoW witness detection
// Automatic state assignment
// Automatic case creation if witnessed
```

### Querying Crimes

```csharp
var record = pawn.GetCrimeRecord();
var suspectedCrimes = record.GetCrimesByState(CrimeVisibilityState.Suspected);
var case = pawn.Map.World.GetJusticeManager().GetActiveCase(pawn);
```

### State Transitions

```csharp
// Hidden → Suspected (during interrogation)
crime.TransitionToSuspected(witnesses: new List<Pawn> { interrogator });

// Suspected → Convicted (player action)
crime.TransitionToConvicted(punishment: selectedPunishment);
```

---

## Testing Strategy

### Unit Testing Areas

- Crime state transitions
- Evidence calculation
- Case management (one per pawn)
- Save/load integrity
- Witness detection accuracy

### Integration Testing

- Full crime lifecycle
- UI displays correctly
- Punishment execution
- Social impact propagation
- Performance with large colonies

### Edge Cases

- Pawn dies during investigation
- Pawn leaves map with open case
- Multiple crimes in rapid succession
- False accusation loops
- Corrupted save data recovery

---

## Future Architecture Plans

### Phase 6+ Features

- Infiltrator hidden identities
- False evidence planting
- Corruption of investigators
- Conspiracy detection
- Courtroom trials (optional)

### Scalability

- Support for 50+ colonists
- Hundreds of tracked crimes
- Performance optimization
- Memory management
- Save file compression

---

## Conclusion

Law and Order uses a **component-based, modular architecture** that integrates deeply with RimWorld's systems while maintaining clean separation of concerns. The three-state crime tracking system provides the foundation for emergent narratives, while Fog of War integration creates genuine uncertainty and investigation gameplay.

**Key Architectural Strengths:**
- ✅ Clean separation of crime tracking, investigation, and punishment
- ✅ Extensive use of RimWorld's component system
- ✅ Proper save/load implementation
- ✅ Modular design allows feature additions
- ✅ Performance-conscious with optimization strategies

**For Developers:**
- Study `Hediff_Crimes.cs` for crime tracking implementation
- Study `FogOfWarUtils.cs` for witness detection
- Study `CriminalCase.cs` for case management
- Study `MainTabWindow_Justice.cs` for UI patterns
- Study `CrimeDetectionPatches.cs` for Harmony patching examples
