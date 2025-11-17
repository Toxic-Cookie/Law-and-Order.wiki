# Evidence System

## Overview

The evidence system manages all forms of proof used to build criminal cases. It includes physical clues, witness testimonies, confessions, and circumstantial evidence. Evidence directly affects conviction likelihood and case outcomes.

## Related Pages
- [Crime Detection](Crime-Detection.md) - How evidence is initially gathered
- [Clue System](Clue-System.md) - Physical crime scene clues
- [Investigation System](Investigation-System.md) - Using evidence in investigations
- [Trial System](Trial-System.md) - Presenting evidence at hearings
- [Interrogation System](Interrogation-System.md) - Obtaining confessional evidence

---

## Evidence Types

### 1. Physical Evidence (Clues)

**Definition**: Tangible items or traces left at crime scenes

**Types**:
- Blood stains
- Footprints
- Tool marks
- Dropped items
- Fabric scraps
- Fingerprint traces

**Characteristics**:
- Requires analysis by investigator
- Progressive revelation system
- Can degrade over time
- Can be planted (false evidence)
- Highest reliability when genuine

**See [Clue System](Clue-System.md) for complete details**

### 2. Testimonial Evidence (Witnesses)

**Definition**: Accounts from pawns who observed crimes

**Sources**:
- Direct eyewitnesses
- Pawns who discovered aftermath
- Multiple corroborating witnesses

**Characteristics**:
- Reliability affected by distance, lighting, relationships
- Can be false (grudge-based lies)
- Multiple witnesses increase strength
- Immediate availability (no analysis needed)

**Strength Factors**:
```csharp
float baseStrength = witnesses.Count * 0.2f; // Up to 0.6

// Bonus for proximity
if (withinThreeCells) strength += 0.3f;

// Penalty for darkness
if (lowLight) strength *= 0.5f;

// Bonus for multiple independent witnesses
if (witnesses.Count >= 3) strength += 0.2f;
```

### 3. Confessional Evidence

**Definition**: Admissions of guilt from suspects

**Sources**:
- Interrogation confessions
- Voluntary admissions
- Deathbed confessions

**Characteristics**:
- Very high reliability (0.7-0.9 strength)
- Can reveal hidden crimes
- Rare (depends on interrogation skill)
- Can be false (coerced or protective)

**Code**:
```csharp
if (confessionSuccessful)
{
    crime.wasConfessed = true;
    crime.evidenceStrength = Math.Max(crime.evidenceStrength, 0.7f);
    crime.TransitionToSuspected();
}
```

### 4. Circumstantial Evidence

**Definition**: Indirect evidence suggesting guilt

**Sources**:
- Pawn location during crime
- Possession of stolen items
- Motive (relationships, grudges)
- Opportunity (access to location)

**Characteristics**:
- Lower reliability (0.1-0.3 strength)
- Cumulative effect important
- Can create reasonable doubt
- Often combined with other evidence

**Future implementation**

---

## Evidence Class Structure

### Base Evidence Class

```csharp
public class Evidence : IExposable
{
    // Core identification
    public EvidenceType type;
    public Crime linkedCrime;
    public Pawn linkedSuspect;

    // Reliability and quality
    public float strength;          // 0.0-1.0 contribution to case
    public float reliability;       // 0.0-1.0 how trustworthy
    public bool analyzed;           // Has been studied?

    // Source tracking
    public Pawn discoveredBy;       // Who found it
    public int tickDiscovered;      // When found
    public IntVec3 location;        // Where found

    // False evidence detection
    public bool isPlanted;          // Was this fabricated?
    public Pawn plantedBy;          // Who planted it
    public float plantQuality;      // How convincing is fake?

    public void ExposeData() { /* ... */ }
}

public enum EvidenceType
{
    Physical,       // Clues and objects
    Testimonial,    // Witness accounts
    Confessional,   // Admissions of guilt
    Circumstantial, // Indirect proof
    Documentary     // Written records (future)
}
```

### Evidence Extension - CrimeInstance

```csharp
public class CrimeInstance
{
    // Evidence tracking
    public List<Evidence> evidence = new List<Evidence>();
    public float evidenceStrength = 0f; // Cumulative 0-1

    // Specific evidence flags
    public List<Pawn> witnesses = new List<Pawn>();
    public bool wasConfessed = false;
    public bool wasInvestigated = false;
    public List<CrimeSceneClue> linkedClues = new List<CrimeSceneClue>();

    // False accusation markers
    public bool isFalseAccusation = false;
    public Pawn actualPerpetrator; // If falsely accused
    public List<Evidence> plantedEvidence = new List<Evidence>();

    public void AddEvidence(Evidence evidence)
    {
        this.evidence.Add(evidence);
        RecalculateEvidenceStrength();
    }

    private void RecalculateEvidenceStrength()
    {
        // Sum all evidence contributions
        evidenceStrength = evidence.Sum(e => e.strength * e.reliability);
        evidenceStrength = Mathf.Clamp01(evidenceStrength);
    }
}
```

---

## Evidence Collection

### Automatic Collection

**When crimes occur**:
1. Witnesses automatically detected via FoW
2. Clues spawn at crime scene (1-3 clues)
3. Evidence strength calculated immediately

```csharp
public static void OnCrimeCommitted(Pawn perpetrator, CrimeTypeDef crimeType, IntVec3 location, Map map)
{
    var crime = new CrimeInstance { /* ... */ };

    // Automatic witness detection
    var witnesses = GetWitnesses(location, map, perpetrator);
    if (witnesses.Any())
    {
        crime.witnesses = witnesses;
        crime.evidenceStrength = CalculateEvidenceStrength(witnesses, location, crime);
        crime.TransitionToSuspected(witnesses);
    }

    // Automatic clue spawning
    ClueGenerator.GenerateCluesForCrime(crime, perpetrator, location, map);
}
```

### Active Collection

**Player-initiated**:
1. Assign colonists to analyze clues (WorkGiver_AnalyzeClue)
2. Conduct interrogations to obtain confessions
3. Search crime scene for missed evidence (future)
4. Review security footage (future)

---

## Evidence Strength System

### Strength Tiers

| Range | Quality | Conviction Likelihood | Description |
|-------|---------|----------------------|-------------|
| 0.0-0.3 | Weak | 20% | Insufficient for conviction, needs more evidence |
| 0.3-0.5 | Moderate | 50% | Could convict but uncertain |
| 0.5-0.7 | Strong | 75% | Likely conviction |
| 0.7-0.9 | Very Strong | 90% | High confidence |
| 0.9-1.0 | Overwhelming | 99% | Certainty beyond doubt |

### Cumulative Calculation

Evidence from multiple sources stacks:

```
Example Case:
- 2 eyewitnesses: +0.4
- Blood clue analyzed: +0.3
- Confession: +0.5
= Total: 1.2 (capped at 1.0)

Final: 1.0 (Overwhelming)
```

### Evidence Quality Modifiers

**Environmental**:
- Good lighting: ×1.0
- Poor lighting: ×0.5
- Darkness: ×0.3

**Temporal**:
- Immediate (< 1 hour): ×1.0
- Recent (< 1 day): ×0.9
- Old (< 7 days): ×0.7
- Ancient (> 30 days): ×0.3

**Investigator Skill**:
- Expert (15+ Intellectual): ×1.3
- Skilled (10-14): ×1.0
- Novice (5-9): ×0.8
- Unskilled (0-4): ×0.5

---

## Evidence Analysis

### Clue Study Process

**See [Clue System](Clue-System.md) for detailed mechanics**

**Summary**:
1. Colonist with Intellectual skill assigned
2. Study duration ~600 ticks (10 seconds) per progress point
3. Progressive revelations at 25%, 50%, 100%
4. Links clue to suspect when complete
5. Adds evidence to crime record

### Witness Interview Process

**Future Feature**

**Planned**:
1. Warden interviews witness
2. Social skill check determines detail quality
3. Cross-reference with other testimony
4. Detect contradictions/lies
5. Update case evidence

---

## Planted Evidence Detection

### How Planted Evidence Works

Smart criminals plant false clues to frame innocents:

```csharp
public static void PlantFalseEvidence(Pawn infiltrator, Crime crime, Pawn scapegoat, IntVec3 location, Map map)
{
    // Generate fake clue
    CrimeSceneClue fakeClue = GenerateFakeClue();

    // Point to scapegoat (NOT real criminal)
    fakeClue.linkedCriminal = scapegoat; // WRONG!
    fakeClue.isPlanted = true;
    fakeClue.plantedBy = infiltrator;

    // Quality depends on infiltrator intelligence
    fakeClue.clueQuality = 0.8f + (intelligence * 0.2f);

    // Spawn at crime scene
    GenSpawn.Spawn(fakeClue, location, map);
}
```

### Detection Mechanics

Planted evidence can be discovered during investigation:

```csharp
private static bool AttemptPlantedEvidenceDetection(Evidence evidence, Pawn investigator)
{
    if (!evidence.isPlanted)
        return false; // Nothing to detect

    float detectionChance = 0.1f; // Base 10%

    // Investigator skills help
    detectionChance += investigator.IntellectualSkill * 0.02f;
    detectionChance += investigator.SocialSkill * 0.015f;

    // Poor quality fakes easier to spot
    detectionChance += (1.0f - evidence.plantQuality) * 0.4f;

    return Rand.Chance(detectionChance);
}
```

### Consequences of Detection

When planted evidence discovered:
1. Evidence marked as fake/unreliable
2. Evidence strength removed from case
3. Real perpetrator investigated
4. Frame-up attempt exposed

---

## Evidence Presentation

### In Justice UI

**Open Cases Tab**:
- Evidence strength meter (0-100%)
- Evidence list with icons
- Witness count and names
- Analysis status (complete/incomplete)

**Crime Details Tooltip**:
```
Evidence: 75% (Strong)

Witnesses (2):
- Alice (reliable)
- Bob (saw from distance)

Physical Clues (1):
- Blood stain (analyzed, matches suspect)

Confessions: None
```

### In Court Hearings

**See [Trial System](Trial-System.md)**

Evidence affects hearing quality and outcomes:
- Strong evidence → better outcomes
- Weak evidence → worse outcomes
- Planted evidence → potential wrongful conviction

---

## Evidence Reliability

### Reliability Factors

**Witness Reliability**:
- Distance to crime: Close = high, far = low
- Lighting conditions: Bright = high, dark = low
- Relationship to accused: Friend = biased low, enemy = biased low, neutral = high
- Intelligence: Smart witnesses more reliable

**Physical Evidence Reliability**:
- Analysis quality: Expert = high, novice = low
- Evidence age: Fresh = high, degraded = low
- Chain of custody: Secured = high, unguarded = low (future)
- Contamination: Clean = high, tampered = low

**Confessional Reliability**:
- Voluntary: High (0.9)
- Interrogated: Moderate (0.7)
- Coerced: Low (0.4) - future
- Protecting someone: False (0.0) - future

### Reliability in Calculations

```csharp
float effectiveStrength = evidence.strength * evidence.reliability;

// Example:
// Strong evidence (0.8) but low reliability (0.4)
// = 0.8 × 0.4 = 0.32 effective strength (weak)
```

---

## Integration with Other Systems

### With Crime Detection
Crime occurs → Witnesses/clues auto-gathered → Evidence created → Case strength calculated

### With Investigation
Hidden crime → Clue analysis → Evidence links to suspect → Crime revealed

### With Interrogation
Interrogation → Confession → Evidence added → Case strengthened

### With Trials
Evidence presented → Quality affects outcome → Conviction decision

### With Social System
Strong evidence → Just conviction → Colony morale positive
Weak evidence → Wrongful conviction → Colony morale negative

---

## Future Enhancements

**Planned**:
- Documentary evidence (written confessions, logs)
- Security camera footage
- DNA testing (late-game technology)
- Evidence degradation over time
- Evidence contamination mechanics
- Chain of custody tracking
- Evidence storage requirements
- Forensic laboratory building

**Under Consideration**:
- Evidence tampering by corrupt officials
- Evidence theft/destruction events
- Evidence quality visible to player before trial
- Evidence contradictions highlighted in UI
- Expert witness testimonies
- Evidence appeal system post-conviction
