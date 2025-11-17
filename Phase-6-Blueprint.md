# Phase 6: False Accusations & Infiltration - Complete Design Blueprint

**Version:** 1.0
**Date:** November 16, 2025
**Status:** Foundation Complete (15% of total phase)
**Estimated Scope:** 4-6 weeks full implementation

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Design Philosophy & Goals](#design-philosophy--goals)
3. [Foundation Status (Complete)](#foundation-status-complete)
4. [Core Systems (Planned)](#core-systems-planned)
5. [Implementation Roadmap](#implementation-roadmap)
6. [Success Metrics](#success-metrics)

---

## Executive Summary

Phase 6 represents a transformative expansion of the Law and Order mod, implementing Dwarf Fortress-inspired systems for **false accusations**, **hidden identities**, **espionage**, and **social manipulation**. This phase converts the mod from a crime-tracking system into a **deep investigative thriller** where players must navigate uncertain information, unreliable witnesses, and active saboteurs.

### Key Features

**Deception & Intrigue:**
- Sanguophages and infiltrators hide their true identities using fake names and backgrounds
- Bad actors conduct espionage to gather intelligence on colony defenses and valuables
- Manipulated colonists become accomplices who sabotage during raids
- False accusations based on grudges, mistakes, and intentional frame-ups

**Evidence & Investigation:**
- Physical clues left at crime scenes (inspired by Anomaly DLC's Sightstealer mechanics)
- Clues can be discovered, studied, and linked to criminal cases
- Evidence planting by intelligent criminals to frame innocents
- Progressive revelation system as investigation deepens

**Social Dynamics:**
- Witness reliability affected by distance, lighting, relationships, and intelligence
- Opinion modifiers cascade through social networks
- Colony morale impacts from unjust convictions
- Accomplice recruitment based on mood, traits, and backstories

**Espionage Consequences:**
- Intelligence transmitted when infiltrators leave the map
- Harder raids with tactical advantages (sappers, drop pod strikes on valuables)
- Player warnings about unchecked espionage
- Multiple infiltrator visits required to gather complete intelligence

### Design Pillars

1. **Emergent Narratives Over Balance** - Create memorable stories, even if "unfair"
2. **Player Agency Through Investigation** - Feel like a detective, make mistakes
3. **Moderate Drama** - 10-15% false accusation rate for engaging uncertainty
4. **Theatrical Presentation** - Dramatic reveals, event messages, storytelling emphasis
5. **Intelligent Adversaries** - Bad actors use Intelligence stat to determine behavior cleverness

---

## Design Philosophy & Goals

### Inspiration: Dwarf Fortress Justice System

From the DF design philosophy document:

> **"False Accusations create drama, not frustration"**
>
> - Innocent colonist falsely accused and executed
> - Vampire frames someone else for murder
> - Colony torn apart by false accusations
> - Infiltrator corrupts justice system from within

### Core Goals

**1. Uncertainty is Engaging**
- Players never have perfect information
- Must weigh conflicting evidence and testimony
- Investigation reveals truth, but requires effort and skill
- Mistakes have permanent, story-defining consequences

**2. Active Adversaries**
- Infiltrators aren't passive threats waiting to be discovered
- They actively work to undermine the colony
- Intelligence stat creates smart vs. dumb criminals
- Multiple infiltrators can create conspiracy networks

**3. Social Networks Matter**
- Crimes ripple through relationships
- Friends defend, enemies accuse
- Witnesses have biases
- Unjust convictions destroy colony morale

**4. Investigation is Rewarding**
- Finding clues feels like detective work
- Interrogations can break cases or lead astray
- Evidence builds a compelling picture
- Truth discovery is a climactic moment

### What This System is NOT

**Not Optional:**
- False accusations are core to the drama
- **Cannot be disabled** - this is a fundamental feature
- Designed to create tension, not convenience
- Fully integrated with all other mod systems

**Not Deterministic:**
- No "solve crime" button
- Investigation requires time, skill, and luck
- Wrong conclusions are possible and intentional

**Not Fair:**
- Innocent pawns can be convicted and executed
- Players must live with mistakes
- System intentionally creates cascading failures

---

## Foundation Status (Complete)

### Phase 6.1: Foundation ✅ COMPLETE

**Completion Date:** November 16, 2025
**Files Created:** 3 (690 lines)
**Build Status:** ✅ 0 Errors, 0 Warnings

#### 1. HiddenIdentity System

**File:** `Source/Infiltration/HiddenIdentity.cs` (170 lines)

Core data structure for concealed identities:
- Progressive discovery system (0-100% progress)
- Intelligence stat (0.0-1.0) determines behavior complexity
- Masked traits (Psychopath, Bloodlust hidden from player)
- Automatic sanguophage gene masking
- Display identity (fake name, backstory) vs. true identity

**Discovery Mechanics:**
- **Behavioral clues:** 5-10% discovery each
  - Never seen eating normal food
  - Always works night shift, sleeps during day
  - Avoids social gatherings
  - No relationships formed after 30+ days

- **Investigation clues:** 15-25% discovery each
  - Interrogation reveals inconsistencies
  - Background check fails
  - Witness recognizes from hostile faction
  - Blood analysis reveals sanguophage gene

- **Crime clues:** 30-50% discovery each
  - Caught feeding on colonist
  - Spotted planting evidence
  - Intercepted intelligence transmission
  - Sabotage witnessed directly

#### 2. CompHiddenIdentity ThingComp

**File:** `Source/Infiltration/CompHiddenIdentity.cs` (230 lines)

ThingComp attached to pawns with hidden identities.

**Infiltrator Reactions (by Intelligence Stat):**

**All Infiltrators:**
- FleeMap: Try to escape when revealed
- FightToTheEnd: Go down fighting

**Intelligence > 0.6:**
- FakeInnocence: "This is a misunderstanding!"
- AttemptBribery: Offer to reveal secrets

**Intelligence > 0.8:**
- ActivateAccomplices: Trigger sabotage immediately
- TransmitIntelNow: Emergency intelligence transmission

**Fake Identity Generation:**
```csharp
private HiddenIdentity GenerateFakeIdentity()
{
    var identity = new HiddenIdentity();

    // Generate believable fake name
    identity.displayName = NameGenerator.GenerateInnocentName();

    // Create fake backstory (matches colony culture)
    identity.displayBackstory = BackstoryGenerator.GenerateCoverStory(
        pawn.story.Childhood.identifier,
        desiredSkills: new[] { "Social", "Crafting" } // Innocent skills
    );

    // Mask sanguophage gene
    identity.maskSanguophageStatus = pawn.genes?.HasActiveGene(GeneDefOf.Bloodfeeder) ?? false;

    // Hide suspicious traits
    identity.maskedTraits = new List<string>();
    if (pawn.story.traits.HasTrait(TraitDefOf.Psychopath))
        identity.maskedTraits.Add("Psychopath");
    if (pawn.story.traits.HasTrait(TraitDefOf.Bloodlust))
        identity.maskedTraits.Add("Bloodlust");

    // Intelligence determines how well they hide
    identity.intelligenceStat = CalculateIntelligence(pawn);

    return identity;
}
```

#### 3. CrimeSceneClue System

**File:** `Source/Investigation/CrimeSceneClue.cs` (290 lines)

Physical evidence Things that spawn at crime scenes with progressive revelation as clues are studied.

**7 Clue Types:**
1. **BloodStain** - Blood at crime scene
2. **Footprint** - Shoe prints
3. **ToolMark** - Damage pattern
4. **DroppedItem** - Item left behind
5. **FabricScrap** - Torn clothing
6. **FingerprintTrace** - Touch evidence
7. **WitnessReport** - Verbal clue from interrogation

**Progressive Revelation System:**
- **25% study:** Initial analysis (basic clue type)
- **50% study:** Detailed examination (points to suspect, 85% accuracy)
- **100% study:** Complete profile (near-certain identification, 95-100% accuracy)

**Clue Quality Factors:**
- Lighting at crime scene
- Criminal haste (witnessed = rushed = better clues)
- Criminal intelligence (smart criminals leave fewer/worse clues)
- Planted evidence has quality based on planter's intelligence

#### 4. Extended Crime & Evidence Classes

**Crime Class Extensions:**
```csharp
public class Crime : IExposable
{
    // EXISTING Phase 1-5 fields...

    // NEW Phase 6 fields
    public bool isFalseAccusation;              // Is this a false accusation?
    public Pawn actualPerpetrator;              // If false, who really did it?
    public Pawn falselyAccused;                 // Who was blamed?
    public List<CrimeSceneClue> clues;          // Physical evidence
    public List<CrimeSceneClue> plantedEvidence;// Fake clues
    public IntVec3 location;                    // Crime scene location
}
```

**Evidence Class Extensions:**
```csharp
public class Evidence : IExposable
{
    // EXISTING fields...

    // NEW Phase 6 fields
    public bool isPlanted;                      // Was this fabricated?
    public Pawn plantedBy;                      // Who planted it?
    public List<ClueRevelation> revelations;    // Progressive discovery
}
```

#### 5. Phase 6 Settings

**Six new tuning parameters** (God Mode only):
- **False Accusation Rate:** 0-30% (default 12%)
  - Percentage of witnessed crimes that are false reports
  - Applies to grudge-based and infiltrator-created accusations

- **Infiltrator Spawn Chance:** 0-15% (default 5%)
  - Percentage of visitors/joiners who are infiltrators
  - Scales with storyteller difficulty

- **Max Accomplices per Infiltrator:** 0-5 (default 2)
  - Limits manipulation to prevent entire colony compromised

- **Truth Discovery Chance:** 5-40% (default 15%)
  - Base chance per investigation to reveal false accusation
  - Modified by investigator skills (Intellectual, Social)

- **Clues Per Crime (Min/Max):** 0-5 (default 1-3)
  - Number of clues spawned at crime scenes
  - Smart criminals reduce clue count

#### 6. Translation Keys

**60+ Phase 6 translation keys** covering:
- Settings descriptions (6 keys)
- Hidden identity revelation (10 keys)
- Clue types and analysis (15 keys)
- Witness reliability (8 keys)
- Truth discovery (8 keys)
- False accusation indicators (10 keys)
- Infiltrator reactions (6 keys)
- Intelligence gathering (5 keys)
- Accomplice system (8 keys)
- Social impact thoughts (12 keys)
- Sanguophage frame-ups (5 keys)

---

## Core Systems (Planned)

### 4.2 Clue & Evidence System (Phase 6.2)

**Goal:** Physical evidence at crime scenes

**Features:**
- Clues spawn at crime locations based on crime type
- Study/analysis jobs for wardens/researchers
- Progressive revelation (25% → 50% → 100% study)
- Evidence planting by smart criminals
- Clue decay (fade after 10 days)

**Clue Generation:**
```csharp
public static void GenerateCluesForCrime(
    Crime crime,
    Pawn criminal,
    IntVec3 location,
    Map map)
{
    // Intelligence determines if criminal leaves clues
    float clueLikelihood = 1.0f;

    var hiddenIdentity = criminal.TryGetComp<CompHiddenIdentity>();
    if (hiddenIdentity != null)
    {
        // Smart criminals leave fewer clues
        clueLikelihood -= hiddenIdentity.identity.intelligenceStat * 0.5f;
    }

    int numClues = GetClueCountForCrime(crime.crimeType);

    for (int i = 0; i < numClues; i++)
    {
        if (Rand.Chance(clueLikelihood))
        {
            SpawnClue(crime, criminal, location, map);
        }
    }
}
```

### 4.3 Intelligence Gathering System (Phase 6.5)

**Goal:** Espionage and raid buffs

**Intelligence Categories:**
1. **Defense Intel:** Turret counts, killbox locations, colonist combat skills
2. **Wealth Intel:** Storage locations, high-value items, silver caches
3. **Schedule Intel:** Guard shifts, unmanned periods, colonist routines
4. **Layout Intel:** Critical infrastructure, power grids, prisoner locations

**Intel Usage:**
- **Defense Intel:** Faction uses sappers to avoid killboxes, scales raid size
- **Wealth Intel:** Drop pod assaults on storage rooms
- **Schedule Intel:** Night raids during low-guard periods
- **Layout Intel:** Multi-pronged coordinated assaults

**Transmission:**
Intel transmitted when infiltrator leaves map (DeSpawn event). Player receives warning about intelligence quality (Low/Moderate/High threat).

### 4.4 False Accusation System (Phase 6.3)

**Goal:** Grudge-based false reports and sanguophage frame-ups

**Grudge-Based False Reports:**
```csharp
private static bool ShouldFileFalseReport(Pawn witness, Pawn suspect, Crime crime)
{
    // Check for grudge
    float opinion = witness.relations?.OpinionOf(suspect) ?? 0f;
    if (opinion < -20)
    {
        // Strong negative opinion increases false report chance
        float grudgeChance = 0.12f; // 12% base
        grudgeChance += Mathf.Abs(opinion) / 500f; // Very low opinion = higher chance

        if (Rand.Chance(grudgeChance))
        {
            return true; // File false report
        }
    }

    return false;
}
```

**Sanguophage Frame-Ups:**
- Smart sanguophages choose scapegoats (pawns with negative traits)
- Plant false evidence at murder scenes
- Act as "witness" to their own framing
- Prefer victims with few friends (less colony backlash)

**Truth Discovery:**
- Investigation can reveal false accusations (15% base chance)
- Interrogation reveals inconsistencies
- Planted evidence quality affects detection chance
- Truth revelation triggers dramatic event, exonerates innocent

### 4.5 Social Manipulation & Accomplice System (Phase 6.6)

**Goal:** Accomplice recruitment and sabotage

**Recruitment Vulnerability:**
- Low mood (< 30%): +20% recruitment chance
- Traits: Greedy (+15%), Jealous (+12%), Depressive (+10%)
- Backstories: Criminal past, rebel, outcast (+10%)
- Relationship: Friend of infiltrator (+15%)

**Sabotage Tasks:**
- **Intelligence > 0.7:** Disable turrets, open gates
- **Intelligence > 0.5:** Start fires, break equipment
- **All:** Cause distractions

**Sabotage Execution:**
Triggered during hostile raids:
- Disable up to 2 turrets (70% damage)
- Open up to 3 doors (including defenses)
- Start 2-3 fires in colony
- Break critical equipment

**Discovery:**
- 30% chance to be caught sabotaging
- Reveals both accomplice and recruiter
- Social cascade (betrayal thoughts, relationship damage)

### 4.6 Witness Reliability System (Phase 6.7)

**Goal:** Credibility tracking for testimony

**Reliability Factors:**
- **Distance:** Closer = more reliable (0-1 scale)
- **Lighting:** Dark (×0.6 penalty), dim (×0.75 penalty)
- **Sight Capacity:** Cataracts, old age reduce reliability
- **Relationship Bias:** Friend (-0.2), enemy (-0.3) - both reduce reliability!
- **Intelligence:** Intellectual skill affects observation quality

**Reliability Categories:**
- **0.8+:** Highly Reliable (green)
- **0.6-0.8:** Reliable (yellow-green)
- **0.4-0.6:** Questionable (yellow)
- **0.2-0.4:** Unreliable (orange)
- **< 0.2:** Very Unreliable (red)

**UI Display:**
Shows reliability bar and score for each witness in case details. Tooltips explain factors (distance, lighting, bias, etc.).

### 4.7 Social Relationship Impact System (Phase 6.7)

**Goal:** Crimes and convictions ripple through social networks

**New Thought Types:**
- **VictimOfCrime:** -40 opinion of criminal
- **WitnessedCrime:** -25 opinion of criminal
- **FriendVictimized:** -30 opinion of criminal (friend was victim)
- **FriendAccused:** -15 opinion of accuser (friend was accused)
- **UnjustConviction:** -8 mood for 30 days (colony-wide)
- **InnocentlyAccused:** +20 opinion of innocent (sympathy)
- **ExecutedInnocent:** -15 mood for 60 days (devastating)
- **FramedInnocent:** Anger at real criminal

**Cascading Effects:**
1. Crime occurs → Victim hates criminal
2. Witnesses hate criminal
3. Friends of victim hate criminal
4. Friends of criminal defend them (hate accusers)
5. If convicted → Colony mood boost
6. If unjust conviction → Colony morale tanks
7. If truth revealed → Sympathy for innocent, anger at real criminal

---

## Implementation Roadmap

### Phase 6.1: Foundation (Week 1) ✅ COMPLETE
- [x] Create HiddenIdentity class with save/load
- [x] Implement CompHiddenIdentity ThingComp
- [x] Create CrimeSceneClue Thing class
- [x] Extend Crime class with Phase 6 fields
- [x] Extend Evidence class with planting support
- [x] Add Phase 6 settings to mod settings
- [x] Create translation keys (60+ keys)

### Phase 6.2: Clue & Evidence System (Week 2)
- [ ] Implement ClueGenerator system
- [ ] Create clue ThingDefs (7 types)
- [ ] Implement clue study/analysis jobs (JobDriver_AnalyzeClue)
- [ ] Create progressive revelation system
- [ ] Add evidence planting mechanics
- [ ] Integrate clues with case UI
- [ ] Test clue spawning and discovery

**Deliverables:**
- Clues spawn at crime scenes (1-3 per crime)
- Colonists can study clues (progress bar)
- Revelations unlock at 25%, 50%, 100%
- Clues link to criminal cases
- UI shows clue evidence in case details

### Phase 6.3: False Accusation System (Week 2-3)
- [ ] Implement grudge-based false reporting (12% rate)
- [ ] Create sanguophage frame-up system
- [ ] Implement truth discovery mechanics (15% base chance)
- [ ] Add false accusation UI indicators
- [ ] Create interrogation false accusation detection
- [ ] Implement exoneration system
- [ ] Add social impact for false convictions

**Deliverables:**
- Grudges trigger false reports (opinion < -20)
- Sanguophages frame innocents for murders
- Investigation can reveal truth
- UI shows false accusation warnings
- Exoneration dismisses false charges
- Social thoughts apply (unjust conviction, executed innocent)

### Phase 6.4: Hidden Identity System (Week 3)
- [ ] Implement fake name generation
- [ ] Create backstory fabrication system
- [ ] Implement gene masking (sanguophage hidden)
- [ ] Create discovery progress system (0-100%)
- [ ] Implement behavioral clue detection
- [ ] Create dramatic reveal events
- [ ] Add infiltrator reaction system (6 reactions)

**Deliverables:**
- Infiltrators spawn with fake identities
- UI shows fake name/backstory/genes
- Investigation reveals true identity progressively
- Dramatic reveals at 100% discovery
- Infiltrator reactions vary by intelligence

### Phase 6.5: Intelligence Gathering (Week 4)
- [ ] Create IntelligenceData structures (4 categories)
- [ ] Implement intelligence gathering jobs
- [ ] Create WorldComponent_IntelligenceNetwork
- [ ] Implement intel transmission on map exit
- [ ] Create FactionComp_RaidIntelligence
- [ ] Implement intel-based raid modifications
- [ ] Add player warnings for espionage

**Deliverables:**
- Infiltrators gather intel (defense, wealth, schedule, layout)
- Intel transmits when leaving map
- Raids use intelligence for tactics (sappers, drop pods, night raids)
- Player receives espionage warnings (Low/Moderate/High threat)

### Phase 6.6: Social Manipulation & Accomplices (Week 4-5)
- [ ] Implement accomplice recruitment system
- [ ] Create CompAccomplice ThingComp
- [ ] Implement vulnerability calculation (mood, traits, backstory)
- [ ] Create sabotage task system (6 task types)
- [ ] Implement raid-triggered sabotage
- [ ] Add accomplice discovery mechanics (30% chance)
- [ ] Create social impact for betrayal

**Deliverables:**
- Vulnerable colonists recruited (20-40% chance if low mood)
- Accomplices sabotage during raids (disable turrets, open gates, start fires)
- Discovery reveals both accomplice and infiltrator
- Colony morale impacts (betrayal thoughts)

### Phase 6.7: Witness Reliability & Social Impact (Week 5)
- [ ] Implement WitnessReliability calculations
- [ ] Add reliability UI to Justice tab
- [ ] Create relationship opinion modifiers (8 thoughts)
- [ ] Implement social network impact system
- [ ] Add unjust conviction thoughts
- [ ] Create false accusation sympathy system
- [ ] Implement friend/enemy cascades

**Deliverables:**
- Witnesses have reliability scores (0.0-1.0)
- UI shows credibility ratings (color-coded bars)
- Crimes affect social networks (cascading opinions)
- Unjust convictions tank morale (-8 mood colony-wide)

### Phase 6.8: Polish & Testing (Week 6)
- [ ] Balance false accusation rates (target 10-15%)
- [ ] Test infiltrator spawn rates (target 5%)
- [ ] Verify all dramatic reveals working
- [ ] Test accomplice sabotage impact
- [ ] Balance intel-based raid difficulty (+30-50% raid points)
- [ ] Performance profiling (< 5ms per tick target)
- [ ] Save/load stress testing
- [ ] Documentation updates

**Deliverables:**
- All systems working smoothly
- Balanced and engaging
- No performance issues (< 5ms per tick)
- Documentation complete

---

## Success Metrics

### Quantitative Metrics

**Rates & Frequencies:**
- **False Accusation Rate:** 10-15% of Suspected crimes
- **Infiltrator Detection Time:** 10-30 days average
- **Accomplice Recruitment Rate:** 20-40% of vulnerable colonists
- **Intel-Based Raid Difficulty:** +30-50% raid points

**Performance:**
- **Tick Performance:** < 5ms per tick for all Phase 6 systems
- **Save File Size:** < 10% increase from Phase 6
- **Memory:** No leaks, reasonable allocation

**Completion:**
- **Code Coverage:** 15,000-20,000 lines
- **New Files:** ~40 files
- **Translation Keys:** 100+ keys

### Qualitative Goals

**Player Should Feel:**
- **Uncertainty:** Can I trust this witness?
- **Detective Excitement:** Finding clues is rewarding
- **Paranoia:** Is anyone an infiltrator?
- **Dramatic Tension:** Reveals are climactic
- **Agency:** Investigation matters, I have control

**Player Should Experience:**
- **Memorable Stories:** Innocent executed, infiltrator exposed after years
- **Moral Dilemmas:** Convict on weak evidence or investigate further?
- **Social Complexity:** Relationships matter in justice decisions
- **Emergent Drama:** Accomplice betrayals, false accusations tearing colony apart

**Player Should NOT Feel:**
- **Helpless:** No way to discover truth (investigation always possible)
- **Frustrated:** System is incomprehensible (UI explains everything)
- **Bored:** Too predictable or deterministic (drama balanced, not overwhelming)
- **Cheated:** Deaths feel random/unfair (player always has agency)

---

## Conclusion

Phase 6 transforms Law and Order from a crime tracking mod into a **deep investigative thriller** inspired by Dwarf Fortress's emergent storytelling. The combination of false accusations, hidden identities, espionage, and social manipulation creates a system where:

1. **No information is certain** - witnesses lie, evidence can be faked, identities are masks
2. **Investigation matters** - player effort uncovers truth, but requires skill and time
3. **Mistakes have consequences** - wrong convictions destroy colony morale permanently
4. **Stories emerge** - infiltrators, frame-ups, betrayals, and dramatic reveals create memorable narratives

**Foundation Status:** ✅ Week 1 of 6 Complete (15%)
**Estimated Total Time:** 4-6 weeks
**Estimated Total Lines:** 15,000-20,000 lines
**Next Step:** Phase 6.2 - Clue & Evidence System

---

**Blueprint Created:** November 16, 2025
**Foundation Implemented:** November 16, 2025
**Status:** Ready for Phase 6.2 Implementation
