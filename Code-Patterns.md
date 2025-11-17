# Law and Order - Code Patterns and Best Practices

**Last Updated:** 2025-11-17
**Purpose:** Common patterns, best practices, and quick reference for developers

---

## Quick Reference

### Most Common Operations

```csharp
// Record a crime with automatic witness detection
CrimeUtils.RecordCrime(
    perpetrator: raider,
    crimeType: CrimeType.Assault,
    location: victim.Position,
    map: victim.Map,
    victim: victim,
    damageDealt: 15f,
    damageType: "Bullet"
);

// Get a pawn's crime record
var record = pawn.GetCrimeRecord();
var suspectedCrimes = record.GetCrimesByState(CrimeVisibilityState.Suspected);

// Check if pawn has open case
bool hasCase = pawn.HasActiveCase();
var case = pawn.Map.World.GetComponent<WorldComponent_JusticeManager>().GetActiveCase(pawn);

// Transition crime states
crime.TransitionToSuspected(witnesses);
crime.TransitionToConvicted(punishment);
```

---

## Pattern 1: Recording Crimes

### Basic Pattern

```csharp
// ALWAYS use CrimeUtils.RecordCrime
// This handles witness detection and state assignment automatically
CrimeUtils.RecordCrime(
    perpetrator: pawn,
    crimeType: CrimeType.Theft,
    location: pawn.Position,
    map: pawn.Map,
    targetThing: stolenThing
);
```

### With Damage Tracking

```csharp
public static void OnPawnDamaged(Pawn victim, DamageInfo dinfo)
{
    if (dinfo.Instigator is Pawn attacker)
    {
        CrimeUtils.RecordCrime(
            perpetrator: attacker,
            crimeType: dinfo.Def.lethalDamage ? CrimeType.Murder : CrimeType.Assault,
            location: victim.Position,
            map: victim.Map,
            victim: victim,
            damageDealt: dinfo.Amount,
            damageType: dinfo.Def.defName
        );
    }
}
```

### With Manual Witness List

```csharp
// If you already have witnesses (rare)
var witnesses = new List<Pawn> { colonist1, colonist2 };
CrimeUtils.RecordCrime(
    perpetrator: criminal,
    crimeType: CrimeType.Vandalism,
    location: building.Position,
    map: building.Map,
    targetThing: building,
    manualWitnesses: witnesses  // Override automatic detection
);
```

---

## Pattern 2: Harmony Patching for Crime Detection

### Postfix Pattern (Most Common)

```csharp
[HarmonyPatch(typeof(Pawn), "Kill")]
public static class Pawn_Kill_Patch
{
    [HarmonyPostfix]
    public static void Postfix(Pawn __instance, DamageInfo? dinfo)
    {
        // Safety checks
        if (__instance == null || !__instance.Spawned)
            return;

        // Extract instigator
        Pawn killer = dinfo?.Instigator as Pawn;
        if (killer == null)
            return;

        // Record the crime
        CrimeUtils.RecordCrime(
            perpetrator: killer,
            crimeType: CrimeType.Murder,
            location: __instance.Position,
            map: __instance.Map,
            victim: __instance,
            damageDealt: dinfo?.Amount ?? 0f,
            damageType: dinfo?.Def.defName
        );

        ModLog.Message($"[Crime] {killer.LabelShort} murdered {__instance.LabelShort}");
    }
}
```

### Prefix Pattern (Rare - Use for Prevention)

```csharp
[HarmonyPatch(typeof(Thing), "Destroy")]
public static class Thing_Destroy_Patch
{
    [HarmonyPrefix]
    public static void Prefix(Thing __instance, DestroyMode mode)
    {
        // Only track intentional destruction, not decay
        if (mode != DestroyMode.KillFinalize)
            return;

        // Determine who destroyed it
        Pawn destroyer = GetDestroyerFromContext(__instance);
        if (destroyer != null && __instance is Building)
        {
            CrimeUtils.RecordCrime(
                perpetrator: destroyer,
                crimeType: CrimeType.PropertyDestruction,
                location: __instance.Position,
                map: __instance.Map,
                targetThing: __instance
            );
        }
    }
}
```

### Transpiler Pattern (Advanced - Avoid Unless Necessary)

```csharp
// Only use when Prefix/Postfix insufficient
// Example: Mid-method injection for performance
[HarmonyPatch(typeof(TargetClass), "TargetMethod")]
public static class Complex_Transpiler_Patch
{
    [HarmonyTranspiler]
    public static IEnumerable<CodeInstruction> Transpiler(IEnumerable<CodeInstruction> instructions)
    {
        // Transpiler logic here
        // Prefer Prefix/Postfix whenever possible
    }
}
```

---

## Pattern 3: Working with Crime Records

### Querying Crimes

```csharp
// Get crime record
var record = pawn.GetCrimeRecord();

// Get crimes by state
var hidden = record.GetCrimesByState(CrimeVisibilityState.Hidden);
var suspected = record.GetCrimesByState(CrimeVisibilityState.Suspected);
var convicted = record.GetCrimesByState(CrimeVisibilityState.Convicted);

// Get visible crimes only (Suspected + Convicted)
var visible = record.GetVisibleCrimes();

// Get crimes by type
var assaults = record.GetCrimes().Where(c => c.crimeType == CrimeType.Assault).ToList();

// Get recent crimes
var recent = record.GetCrimes()
    .Where(c => c.tickCommitted > Find.TickManager.TicksGame - GenDate.TicksPerDay)
    .ToList();
```

### Filtering Crimes

```csharp
// Get unresolved Suspected crimes
var unresolved = pawn.GetCrimeRecord().GetCrimesByState(CrimeVisibilityState.Suspected);

// Get crimes with strong evidence
var strongEvidence = pawn.GetCrimeRecord().GetVisibleCrimes()
    .Where(c => c.evidenceStrength > 0.7f)
    .ToList();

// Get confessed crimes
var confessed = pawn.GetCrimeRecord().GetCrimes()
    .Where(c => c.wasConfessed)
    .ToList();
```

---

## Pattern 4: Case Management

### Getting or Creating a Case

```csharp
// Always use GetOrCreateCase - it enforces one case per pawn
var case = CriminalCase.GetOrCreateCase(pawn);

// Check if case exists first
var justiceManager = Find.World.GetComponent<WorldComponent_JusticeManager>();
var existingCase = justiceManager.GetActiveCase(pawn);
if (existingCase != null)
{
    // Case already open
}
else
{
    // No open case
}
```

### Adding Crimes to a Case

```csharp
// When a crime becomes Suspected, automatically added to case
crime.TransitionToSuspected(witnesses);
// Crime is now in pawn's case

// Manual case management (rare)
var case = CriminalCase.GetOrCreateCase(pawn);
case.AddCrime(crime); // Amendment
```

### Closing Cases

```csharp
// Option 1: Convict all crimes
foreach (var crime in case.crimes)
{
    crime.TransitionToConvicted(punishment);
}
// Case auto-closes when all crimes convicted

// Option 2: Dismiss case
case.CloseCase();
```

---

## Pattern 5: Witness Detection

### Automatic Detection (Preferred)

```csharp
// This is handled automatically by CrimeUtils.RecordCrime
// Just call RecordCrime and witnesses are detected via FoW
CrimeUtils.RecordCrime(perpetrator, crimeType, location, map, victim);
// Witnesses detected automatically
// Evidence strength calculated automatically
// State set to Hidden or Suspected automatically
```

### Manual Witness Checks (For Custom Logic)

```csharp
// Get witnesses at specific location
var witnesses = FogOfWarUtils.GetWitnessesAtLocation(location, map);

// Calculate evidence strength
var evidence = FogOfWarUtils.CalculateEvidenceStrength(location, map, witnesses);

// Check if location is visible to player
var visible = FogOfWarUtils.IsLocationVisible(location, map);

// Get pawn sight range
var sightRange = FogOfWarUtils.GetPawnSightRange(pawn, map);
```

---

## Pattern 6: State Transitions

### Hidden to Suspected

```csharp
// During interrogation
if (confessionSuccessful)
{
    crime.TransitionToSuspected(witnesses: new List<Pawn> { interrogator });
}

// When evidence discovered
if (evidenceFound)
{
    crime.TransitionToSuspected(witnesses: colonistsWhoFoundEvidence);
}
```

### Suspected to Convicted

```csharp
// Player conviction via UI
var punishment = new Punishment_Imprisonment { durationDays = 5 };
crime.TransitionToConvicted(punishment);

// Programmatic conviction (auto-convict feature)
if (crime.evidenceStrength > 0.9f && Settings.autoConvictRedHanded)
{
    var punishment = RecommendedPunishment(crime);
    crime.TransitionToConvicted(punishment);
}
```

---

## Pattern 7: Punishment Execution

### Creating Punishments

```csharp
// Imprisonment
var imprisonment = new Punishment_Imprisonment
{
    targetPawn = criminal,
    durationDays = 5,
    type = PunishmentType.Imprisonment
};

// Beating
var beating = new Punishment_Beating
{
    targetPawn = criminal,
    beatingSeverity = 2,
    executioner = GetBestGuard(),
    type = PunishmentType.Beating
};

// Execution
var execution = new Punishment_Execution
{
    targetPawn = criminal,
    scheduledTick = Find.TickManager.TicksGame + GenDate.TicksPerDay,
    method = ExecutionMethod.Shooting,
    executioner = GetBestShooter(),
    type = PunishmentType.Execution
};

// Fine
var fine = new Punishment_Fine
{
    targetPawn = criminal,
    amountOwed = 500,
    type = PunishmentType.Fine
};
```

### Executing Punishments

```csharp
// Register with punishment manager
var punishmentManager = Find.World.GetComponent<WorldComponent_PunishmentManager>();
punishmentManager.RegisterPunishment(punishment);

// Execute immediately
punishment.Execute();

// Or let the system handle it
punishmentManager.ProcessPunishments(); // Called every tick
```

---

## Pattern 8: Social Impact

### Applying Thoughts

```csharp
// Victim thoughts
victim.needs.mood.thoughts.memories.TryGainMemory(
    ThoughtDefOf.WasVictimOfCrime,
    perpetrator
);

// Witness thoughts
foreach (var witness in crime.witnesses)
{
    witness.needs.mood.thoughts.memories.TryGainMemory(
        ThoughtDefOf.WitnessedCrime
    );
}

// Punishment thoughts
criminal.needs.mood.thoughts.memories.TryGainMemory(
    ThoughtDefOf.Imprisoned
);
```

### Opinion Modifiers

```csharp
// Victim opinion of perpetrator
victim.relations.TryAffectGoodwillWith(
    perpetrator,
    goodwillChange: -50,
    canSendMessage: false,
    reason: "Committed crime against me"
);

// Colony opinion changes
foreach (var colonist in map.mapPawns.FreeColonistsSpawned)
{
    colonist.relations.TryAffectGoodwillWith(
        criminal,
        goodwillChange: -10,
        canSendMessage: false,
        reason: "Convicted criminal"
    );
}
```

---

## Pattern 9: Investigation Jobs

### Creating Investigation Jobs

```csharp
// Create interrogation job
var interrogationJob = new Job(JobDefOf.LAO_InterrogateCase, suspect)
{
    count = 1,
    expiryInterval = GenDate.TicksPerHour * 2
};

// Assign to warden
warden.jobs.TryTakeOrderedJob(interrogationJob);
```

### WorkGiver Pattern

```csharp
public class WorkGiver_InvestigateCase : WorkGiver_Warden
{
    public override Job JobOnThing(Pawn pawn, Thing t, bool forced = false)
    {
        // Safety checks
        if (!(t is Pawn suspect))
            return null;

        // Check if suspect has open case
        if (!suspect.HasActiveCase())
            return null;

        // Check if investigation possible
        if (!CanInvestigate(pawn, suspect))
            return null;

        // Create job
        return new Job(JobDefOf.LAO_InterrogateCase, suspect);
    }

    private bool CanInvestigate(Pawn warden, Pawn suspect)
    {
        // Check warden can reach suspect
        // Check suspect is in prison
        // Check warden has minimum social skill
        // etc.
        return true;
    }
}
```

---

## Pattern 10: UI Patterns

### Displaying Crime Lists

```csharp
public void DrawCrimeList(Rect rect, List<Crime> crimes)
{
    var listing = new Listing_Standard();
    listing.Begin(rect);

    foreach (var crime in crimes)
    {
        // State badge
        string stateBadge = $"[{crime.GetStateLabel()}]";

        // Crime label
        string label = $"{stateBadge} {crime.crimeType.label}";

        // Evidence info
        if (crime.state == CrimeVisibilityState.Suspected)
        {
            label += $" ({crime.evidenceStrength:P0} evidence, {crime.witnesses.Count} witnesses)";
        }

        // Draw line
        var lineRect = listing.GetRect(30f);
        Widgets.Label(lineRect, label);

        // Tooltip
        if (Mouse.IsOver(lineRect))
        {
            TooltipHandler.TipRegion(lineRect, GetCrimeTooltip(crime));
        }
    }

    listing.End();
}

private string GetCrimeTooltip(Crime crime)
{
    return $"{crime.crimeType.description}\n\n" +
           $"Committed: {GenDate.DateReadoutStringAt(crime.tickCommitted)}\n" +
           $"Location: {crime.location}\n" +
           $"Witnesses: {string.Join(", ", crime.witnesses.Select(w => w.LabelShort))}\n" +
           $"Evidence: {crime.evidenceStrength:P0}";
}
```

### Action Buttons

```csharp
public void DrawActionButtons(Rect rect, CriminalCase case)
{
    float buttonWidth = 100f;
    float x = rect.x;

    // Convict button
    var convictRect = new Rect(x, rect.y, buttonWidth, 25f);
    if (Widgets.ButtonText(convictRect, "LAO_Convict".Translate()))
    {
        Find.WindowStack.Add(new Dialog_SelectPunishment(case));
    }
    x += buttonWidth + 5f;

    // Dismiss button
    var dismissRect = new Rect(x, rect.y, buttonWidth, 25f);
    if (Widgets.ButtonText(dismissRect, "LAO_Dismiss".Translate()))
    {
        Find.WindowStack.Add(Dialog_MessageBox.CreateConfirmation(
            "LAO_ConfirmDismiss".Translate(),
            delegate { case.CloseCase(); }
        ));
    }
    x += buttonWidth + 5f;

    // Investigate button
    var investigateRect = new Rect(x, rect.y, buttonWidth, 25f);
    if (Widgets.ButtonText(investigateRect, "LAO_Investigate".Translate()))
    {
        StartInvestigation(case);
    }
}
```

---

## Pattern 11: Logging Best Practices

### Debug Logging

```csharp
// Use ModLog for all logging
ModLog.Message("[Crime] Crime recorded: " + crime.GetDescription());
ModLog.Warning("[Crime] No witnesses found for crime at " + location);
ModLog.Error("[Crime] Failed to create case for pawn: " + pawn.LabelShort);

// Conditional logging (dev mode only)
if (Prefs.DevMode)
{
    ModLog.Message($"[Debug] Evidence strength: {evidenceStrength:F2}");
}
```

### Performance Logging

```csharp
// Use for performance-critical sections
var stopwatch = System.Diagnostics.Stopwatch.StartNew();

// ... expensive operation ...

stopwatch.Stop();
if (stopwatch.ElapsedMilliseconds > 50)
{
    ModLog.Warning($"[Performance] Witness detection took {stopwatch.ElapsedMilliseconds}ms");
}
```

---

## Pattern 12: Save/Load

### IExposable Implementation

```csharp
public class MyCustomClass : IExposable
{
    private int myInt;
    private string myString;
    private Pawn myPawn;
    private List<Crime> myCrimes;
    private MyNestedClass myNested;

    public void ExposeData()
    {
        // Value types
        Scribe_Values.Look(ref myInt, "myInt", 0);
        Scribe_Values.Look(ref myString, "myString", "default");

        // References (to game objects)
        Scribe_References.Look(ref myPawn, "myPawn");

        // Collections
        Scribe_Collections.Look(ref myCrimes, "myCrimes", LookMode.Deep);

        // Deep objects (custom classes)
        Scribe_Deep.Look(ref myNested, "myNested");

        // Post-load initialization
        if (Scribe.mode == LoadSaveMode.PostLoadInit)
        {
            // Initialize transient fields
            if (myCrimes == null)
                myCrimes = new List<Crime>();
        }
    }
}
```

### Version-Safe Loading

```csharp
public void ExposeData()
{
    int version = 0;
    Scribe_Values.Look(ref version, "version", 0);

    // Always save current version
    if (Scribe.mode == LoadSaveMode.Saving)
    {
        version = 2; // Current version
    }

    // Load based on version
    if (version >= 1)
    {
        Scribe_Values.Look(ref field1, "field1");
    }

    if (version >= 2)
    {
        Scribe_Values.Look(ref field2, "field2");
    }
    else if (Scribe.mode == LoadSaveMode.PostLoadInit)
    {
        // Migrate old data
        field2 = ComputeFromField1(field1);
    }
}
```

---

## Pattern 13: Performance Optimization

### Caching Results

```csharp
private List<Crime> cachedVisibleCrimes;
private int cachedTickLast = -1;

public List<Crime> GetVisibleCrimes()
{
    int currentTick = Find.TickManager.TicksGame;

    // Cache valid for 250 ticks (6 hours game time)
    if (cachedVisibleCrimes != null && currentTick - cachedTickLast < 250)
    {
        return cachedVisibleCrimes;
    }

    // Recalculate
    cachedVisibleCrimes = crimes.Where(c => c.IsVisibleInUI()).ToList();
    cachedTickLast = currentTick;

    return cachedVisibleCrimes;
}
```

### Throttling Updates

```csharp
private int tickLastCheck = 0;
private const int CHECK_INTERVAL = 60; // Check every 60 ticks (1 second)

public override void MapComponentTick()
{
    int currentTick = Find.TickManager.TicksGame;

    // Throttle expensive checks
    if (currentTick - tickLastCheck < CHECK_INTERVAL)
        return;

    tickLastCheck = currentTick;

    // Do expensive work here
    CheckForTrespassers();
}
```

### Lazy Initialization

```csharp
private List<Crime> lazyLoadedCrimes;

public List<Crime> GetAllCrimes()
{
    if (lazyLoadedCrimes == null)
    {
        lazyLoadedCrimes = LoadCrimesFromSave();
    }

    return lazyLoadedCrimes;
}
```

---

## Pattern 14: Hiding Hediffs from UI

### The Visible Property

RimWorld's health UI only shows hediffs where `Visible` returns `true`. To completely hide a hediff from all UI displays, override the `Visible` property.

**Reference**: See `InfantIllness` hediff in Biotech DLC, or `Hediff_HiddenIdentity` in Law & Order.

### Implementation Pattern

```csharp
using Verse;
using RimWorld;

/// <summary>
/// Hediff that stores data but is completely invisible to the player
/// </summary>
public class Hediff_MyHiddenData : HediffWithComps
{
    // Your data fields
    public string secretData;
    public int hiddenValue;

    /// <summary>
    /// Hide this hediff from all UI displays
    /// Override returns false - hediff will never appear in health tab, tooltips, or any UI
    /// </summary>
    public override bool Visible => false;

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Values.Look(ref secretData, "secretData");
        Scribe_Values.Look(ref hiddenValue, "hiddenValue", 0);
    }
}
```

### XML Definition

```xml
<HediffDef>
  <defName>MyMod_HiddenData</defName>
  <hediffClass>MyMod.Hediff_MyHiddenData</hediffClass>
  <label>hidden data</label>
  <description>This hediff stores data invisibly.</description>

  <!-- These properties DON'T actually hide the hediff - only Visible property works! -->
  <!-- But they're good practice to include for data-only hediffs -->
  <isBad>false</isBad>
  <everCurableByItem>false</everCurableByItem>
  <makesSickThought>false</makesSickThought>
  <chronic>true</chronic>

  <initialSeverity>1</initialSeverity>
  <maxSeverity>1</maxSeverity>
</HediffDef>
```

### Usage Example

```csharp
// Add hidden hediff to pawn
var hediff = (Hediff_MyHiddenData)HediffMaker.MakeHediff(
    MyDefOf.MyMod_HiddenData,
    pawn
);
hediff.secretData = "Important secret";
hediff.hiddenValue = 42;
pawn.health.AddHediff(hediff);

// Retrieve hidden hediff
var hiddenData = pawn.health.hediffSet.GetFirstHediffOfDef(MyDefOf.MyMod_HiddenData)
    as Hediff_MyHiddenData;
if (hiddenData != null)
{
    Log.Message($"Secret: {hiddenData.secretData}");
}
```

### Real-World Example: Hidden Identity System

The Law & Order mod uses this pattern for `Hediff_HiddenIdentity`:

```csharp
public class Hediff_HiddenIdentity : HediffWithComps
{
    // Real identity (what we're hiding)
    public Name realName;
    public BackstoryDef realBackstoryChildhood;
    public Faction realFaction;

    // Fake identity (currently active)
    public Name fakeName;
    public string fakeBackstory;

    // Discovery tracking
    public bool identityRevealed;
    public float discoveryProgress; // 0-100%

    /// <summary>
    /// Hide this hediff from all UI displays
    /// </summary>
    public override bool Visible => false;

    // ... ExposeData implementation ...
}
```

This allows the mod to:
1. Store real/fake identity data on the pawn
2. Keep it completely invisible in the health tab
3. Use `pawn.Name = fakeName` for name concealment (no patching needed!)
4. Restore `pawn.Name = realName` when identity is revealed

### Why This Works

```csharp
// From RimWorld's HealthCardUtility.cs
private static IEnumerable<Hediff> VisibleHediffs(Pawn pawn, bool showBloodLoss)
{
    return from d in pawn.health.hediffSet.hediffs
           where !(d is Hediff_MissingPart) &&
                 d.Visible &&  // <-- This is the key check!
                 (showBloodLoss || d.def != HediffDefOf.BloodLoss)
           select d;
}
```

Only hediffs with `Visible == true` are displayed in the health UI. Overriding to return `false` makes the hediff completely invisible.

### Common Use Cases

1. **Data Storage**: Store game state on pawns without cluttering health tab
2. **Hidden Status Effects**: Track conditions player shouldn't know about
3. **Infiltration Systems**: Store spy/infiltrator data secretly
4. **Meta-Information**: Track statistics, timestamps, or other metadata

### Important Notes

- ❌ **Don't confuse with HediffDef properties**: `everCurableByItem`, `makesSickThought`, `chronic` etc. do NOT hide hediffs
- ✅ **Override Visible property**: This is the ONLY way to truly hide a hediff from UI
- ⚠️ **Still appears in dev mode inspect**: Hidden hediffs are visible in debug inspector
- 💾 **Save compatibility**: Works perfectly with save/load system

---

## Common Mistakes to Avoid

### ❌ Don't Do This

```csharp
// DON'T manually create crimes without going through CrimeUtils
var crime = new Crime {
    perpetrator = pawn,
    crimeType = CrimeType.Theft
};
pawn.GetCrimeRecord().AddCrime(crime); // Missing witness detection!

// DON'T query FoW directly in hot paths
for (int i = 0; i < 1000; i++)
{
    var witnesses = FogOfWarUtils.GetWitnessesAtLocation(location, map); // SLOW!
}

// DON'T create multiple cases per pawn
var case1 = new CriminalCase { accused = pawn };
var case2 = new CriminalCase { accused = pawn }; // VIOLATION!

// DON'T skip null checks
pawn.GetCrimeRecord().GetVisibleCrimes(); // CRASH if pawn null!

// DON'T use hard-coded strings for localization
Widgets.Label(rect, "Convicted of crime"); // NOT TRANSLATED!
```

### ✅ Do This Instead

```csharp
// DO use CrimeUtils
CrimeUtils.RecordCrime(pawn, CrimeType.Theft, location, map);

// DO cache witness checks
var witnesses = FogOfWarUtils.GetWitnessesAtLocation(location, map);
for (int i = 0; i < 1000; i++)
{
    ProcessWithWitnesses(witnesses); // Use cached list
}

// DO use GetOrCreateCase
var case = CriminalCase.GetOrCreateCase(pawn);

// DO check for null
if (pawn != null)
{
    var crimes = pawn.GetCrimeRecord()?.GetVisibleCrimes() ?? new List<Crime>();
}

// DO use translation keys
Widgets.Label(rect, "LAO_ConvictedOfCrime".Translate());
```

---

## Quick Start Templates

### New Crime Type

```csharp
// 1. Add to CrimeType enum
public enum CrimeType
{
    // ...
    MyNewCrime
}

// 2. Add localization
<!-- In LawAndOrder_Keys.xml -->
<LAO_Crime_MyNewCrime>My New Crime</LAO_Crime_MyNewCrime>

// 3. Add detection patch
[HarmonyPatch(typeof(TargetClass), "TargetMethod")]
public static class MyNewCrime_Detection_Patch
{
    [HarmonyPostfix]
    public static void Postfix(...)
    {
        CrimeUtils.RecordCrime(
            perpetrator,
            CrimeType.MyNewCrime,
            location,
            map
        );
    }
}
```

### New Punishment Type

```csharp
// 1. Create punishment class
public class Punishment_MyNewPunishment : Punishment
{
    public override void Execute()
    {
        // Implementation
    }

    public override string GetDescription()
    {
        return "LAO_Punishment_MyNew".Translate();
    }

    public override void ExposeData()
    {
        base.ExposeData();
        // Save custom fields
    }
}

// 2. Add to PunishmentType enum
public enum PunishmentType
{
    // ...
    MyNewType
}

// 3. Register in punishment manager
```

---

**End of Code Patterns**

*See also:*
- `Technical-Specifications.md` - Detailed specs
- `Architecture-Overview.md` - System design
- `Development-Setup.md` - Environment setup
