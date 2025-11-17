# Testing Guide

**Last Updated:** 2025-11-16
**Purpose:** Comprehensive testing procedures for Law and Order mod

---

## Testing Philosophy

**Law and Order requires thorough testing because:**

1. **Complex State Management**: Crimes transition through multiple states
2. **FoW Integration**: Witness detection relies on external mod
3. **Save/Load Critical**: Must preserve data across sessions
4. **Performance Sensitive**: Large colonies with many crimes
5. **Emergent Gameplay**: Edge cases create unexpected interactions

**Test early, test often, test thoroughly.**

---

## Quick Test Checklist

Before any release or PR:

- [ ] **Build Test**: Compiles without errors
- [ ] **Load Test**: Mod loads in RimWorld
- [ ] **Feature Test**: Core functionality works
- [ ] **Save/Load Test**: Data persists correctly
- [ ] **Log Test**: No errors in Player.log
- [ ] **Performance Test**: No FPS drops
- [ ] **Compatibility Test**: Works with required mods

---

## 1. Build Testing

### 1.1 Compilation Test

**Objective:** Ensure code compiles cleanly

**Procedure:**
1. Clean solution (Build → Clean Solution)
2. Rebuild (Build → Rebuild Solution)
3. Check Output window for errors
4. Check Error List for warnings

**Success Criteria:**
- ✅ 0 errors
- ✅ 0 warnings (or all warnings justified)
- ✅ DLL created in `Assemblies/` folder
- ✅ DLL deployed to RimWorld mods folder

**Common Issues:**
- Missing references → Check `.csproj`
- Syntax errors → Fix code
- Missing NuGet packages → Restore packages

### 1.2 Post-Build Deployment Test

**Objective:** Verify files deployed correctly

**Check These Locations:**

```
RimWorld/Mods/Law and Order/
├── About/
│   ├── About.xml          ✅ Present
│   └── Preview.png        ✅ Present
├── Assemblies/
│   └── LawAndOrder.dll    ✅ Present, correct size
├── Defs/                  ✅ All XML files present
└── Languages/             ✅ Translation files present
```

**Success Criteria:**
- ✅ All files present
- ✅ DLL is latest version (check timestamp)
- ✅ No old DLLs cached

---

## 2. Load Testing

### 2.1 Mod Load Test

**Objective:** Verify mod loads without errors

**Procedure:**
1. Launch RimWorld
2. Enable Dev Mode
3. Main Menu → Mods
4. Enable Law and Order (and dependencies)
5. Restart RimWorld
6. Check for errors in console (`~` key)

**Success Criteria:**
- ✅ Mod appears in mod list
- ✅ Mod can be enabled
- ✅ No red errors on restart
- ✅ Mod tab shows correct info

**Check Player.log:**
```
Location: %USERPROFILE%\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Player.log
```

**Expected Log Entries:**
```
[LawAndOrder] Mod initialized
[LawAndOrder] Justice Manager loaded
[LawAndOrder] FogOfWar integration: ACTIVE
```

**Error Patterns to Watch:**
```
Could not load type...        → Missing reference
Could not resolve field...    → API change
NullReferenceException...     → Uninitialized field
```

### 2.2 Dependency Test

**Objective:** Verify dependencies load correctly

**Required Dependencies:**
- HugsLib
- Real Fog of War

**Procedure:**
1. Load RimWorld with ONLY Law and Order enabled
2. Check for dependency errors
3. Enable HugsLib → Test
4. Enable Real Fog of War → Test
5. Enable all → Test

**Success Criteria:**
- ✅ Clear error if dependencies missing
- ✅ No errors when dependencies present
- ✅ FoW integration working

---

## 3. Functionality Testing

### 3.1 Crime Recording Test

**Test Case: Assault Crime**

**Setup:**
1. Start new game (dev mode)
2. Create 3+ colonists
3. Draft one colonist with weapon

**Procedure:**
1. Have colonist shoot another colonist
2. Check crime was recorded
3. Verify witnesses detected
4. Check crime state (Hidden vs Suspected)

**Verification:**
```
Dev Tools → Debug Actions → Law and Order → Print Crime Record
Select victim pawn
Check console output
```

**Expected Results:**
- ✅ Crime appears in console
- ✅ Correct perpetrator identified
- ✅ Correct victim identified
- ✅ Witnesses list populated (if in LOS)
- ✅ Evidence strength calculated
- ✅ State = Suspected (if witnessed) or Hidden (if not)

**Test Variations:**
- Crime with witnesses → Should be Suspected
- Crime without witnesses (in darkness/far away) → Should be Hidden
- Multiple crimes → All recorded

### 3.2 Witness Detection Test

**Test Case: FoW Witness Detection**

**Setup:**
1. Create scenario with 5 colonists
2. Place colonists at various distances
3. Enable Real Fog of War

**Test Scenarios:**

| Scenario | Expected Result |
|----------|----------------|
| Crime in front of colonist (5 tiles) | Witnessed |
| Crime behind wall (no LOS) | Not witnessed |
| Crime in darkness (< 30% light) | Reduced evidence |
| Crime 30+ tiles away | Not witnessed |
| Sleeping colonist nearby | Not witnessed |
| Blind colonist nearby | Not witnessed |

**Verification:**
```csharp
// In console after crime
crime.witnesses.Count
crime.evidenceStrength
crime.state
```

**Success Criteria:**
- ✅ LOS respected
- ✅ Distance limits respected
- ✅ Light level affects evidence
- ✅ Disabled pawns don't witness

### 3.3 Case Management Test

**Test Case: Case Creation and Amendment**

**Procedure:**
1. Commit crime with witnesses (becomes Suspected)
2. Check case created
3. Commit second crime by same pawn
4. Verify added to existing case

**Verification:**
```
Open Justice Tab → Open Cases
Should see one case with two crimes
```

**Success Criteria:**
- ✅ One case per pawn
- ✅ Multiple crimes in same case
- ✅ Case ID unique
- ✅ Case displays correctly in UI

### 3.4 State Transition Test

**Test Case: Hidden → Suspected → Convicted**

**Procedure:**
1. **Create Hidden Crime:**
   - Dev Tools → Record test crime with no witnesses
   - Verify state = Hidden
   - Verify not visible in UI

2. **Transition to Suspected:**
   - Interrogate suspect
   - On confession, verify state = Suspected
   - Verify case opened
   - Verify visible in UI

3. **Transition to Convicted:**
   - Open case in Justice Tab
   - Click "Convict"
   - Select punishment
   - Verify state = Convicted
   - Verify punishment assigned

**Success Criteria:**
- ✅ States transition correctly
- ✅ No backward transitions
- ✅ UI updates immediately
- ✅ Notifications sent

### 3.5 Punishment Execution Test

**Test Each Punishment Type:**

**Imprisonment:**
1. Convict with imprisonment (5 days)
2. Verify pawn imprisoned
3. Wait 5 days (dev speed)
4. Verify pawn released
5. Check mood thoughts applied

**Beating:**
1. Convict with beating
2. Verify guard assigned
3. Verify beating delivered
4. Check damage applied
5. Verify pawn not killed (usually)
6. Check mood thoughts

**Execution:**
1. Convict with execution
2. Verify execution scheduled
3. Wait for execution
4. Verify pawn killed
5. Check witness thoughts

**Fine:**
1. Convict with fine
2. Verify silver deducted
3. Check Hediff_Fine applied
4. Verify payment tracking

**Success Criteria:**
- ✅ All punishment types execute
- ✅ Correct effects applied
- ✅ Thoughts applied to pawns
- ✅ No crashes during execution

---

## 4. Save/Load Testing

### 4.1 Basic Save/Load

**Procedure:**
1. Start game with mod enabled
2. Create several crimes (Hidden, Suspected, Convicted)
3. Open cases with various states
4. Assign punishments
5. Save game
6. Close RimWorld
7. Launch RimWorld
8. Load save
9. Verify all data present

**Verification Checklist:**
- [ ] All crimes present
- [ ] Crime states preserved
- [ ] Witnesses still listed
- [ ] Evidence strength same
- [ ] Cases intact
- [ ] Punishments active
- [ ] UI displays correctly

**Success Criteria:**
- ✅ 100% data retention
- ✅ No corruption
- ✅ No errors on load

### 4.2 Save File Size Test

**Objective:** Ensure save files don't bloat

**Procedure:**
1. Note initial save size
2. Create 100 crimes
3. Save
4. Note new save size
5. Calculate crime data size

**Acceptable Limits:**
- 100 crimes should add < 50 KB
- 1000 crimes should add < 500 KB

**If exceeds limits:**
- Check archival system working
- Verify no memory leaks
- Check witness lists cleaned up

### 4.3 Cross-Session Continuity

**Test Case: Punishment Continues After Load**

**Procedure:**
1. Assign 10-day imprisonment
2. Wait 5 days
3. Save and quit
4. Load save
5. Wait 5 more days
6. Verify pawn released

**Success Criteria:**
- ✅ Time counts correctly
- ✅ No duplication
- ✅ Punishment completes

---

## 5. Investigation System Testing

### 5.1 Interrogation Test

**Test Case: Confession Reveals Hidden Crime**

**Setup:**
1. Dev Tools → Record Hidden crime
2. Assign warden with high social skill
3. Have suspect in prison

**Procedure:**
1. Warden interrogates suspect
2. Roll for confession
3. If successful, verify crime revealed
4. Verify state → Suspected
5. Verify case created/amended

**Test Variations:**
- High social warden → High success rate
- Low social warden → Low success rate
- Poor relationship → Reduced success
- Interrogation room bonus → Increased success

**Success Criteria:**
- ✅ Confession reveals Hidden crimes
- ✅ Social skill affects outcome
- ✅ Relationship affects outcome
- ✅ No crashes on failure

### 5.2 Evidence Discovery Test

**Test Case: Crime Scene Clues**

**Procedure:**
1. Commit crime with no witnesses
2. Check for clue spawn (30% chance)
3. Assign colonist to analyze clue
4. Verify suspects revealed
5. Check evidence strength updated

**Success Criteria:**
- ✅ Clues spawn at crime scenes
- ✅ Analysis reveals suspects
- ✅ Evidence strength increases
- ✅ Clues decay over time

---

## 6. UI Testing

### 6.1 Justice Tab Test

**Test All Tab Functions:**

**Open Cases Tab:**
- [ ] Lists all open cases
- [ ] Shows crime details
- [ ] Evidence bars display correctly
- [ ] Witness counts accurate
- [ ] Buttons functional (Convict, Dismiss, Investigate)

**Convictions Tab:**
- [ ] Lists convicted crimes
- [ ] Shows punishment status
- [ ] Progress bars accurate
- [ ] Historical data preserved

**Settings Tab:**
- [ ] Settings save/load
- [ ] Checkboxes functional
- [ ] Changes take effect immediately

**Success Criteria:**
- ✅ No UI errors
- ✅ All data displays correctly
- ✅ Buttons work
- ✅ Scrolling smooth
- ✅ No layout overlap

### 6.2 Pawn Inspect Tab Test

**ITab_Pawn_Judiciary:**

**Procedure:**
1. Select pawn with crimes
2. Open "Judiciary" tab
3. Verify crimes listed
4. Check state labels correct
5. Verify tooltips display

**Success Criteria:**
- ✅ Tab appears
- ✅ Crimes listed
- ✅ State badges correct ([HIDDEN], [SUSPECTED], [CONVICTED])
- ✅ Tooltips informative
- ✅ No overlap with other tabs

---

## 7. Performance Testing

### 7.1 FPS Test

**Objective:** Ensure no significant FPS drops

**Baseline:**
1. Load game without mod
2. Note FPS (Dev Mode → Show Performance Stats)
3. Enable mod
4. Note FPS change

**Acceptable Impact:**
- Minor (<5 FPS): Acceptable
- Moderate (5-10 FPS): Investigate
- Major (>10 FPS): Unacceptable

**Stress Test:**
1. Create 100+ crimes
2. Open Justice Tab
3. Check FPS during rendering
4. Scroll through crime lists

**Success Criteria:**
- ✅ <5 FPS drop on average
- ✅ UI rendering > 30 FPS
- ✅ No stuttering

### 7.2 Tick Performance Test

**Objective:** Measure tick performance impact

**Procedure:**
1. Dev Mode → Performance Profiler
2. Enable "Law and Order" profiling
3. Play for 5 minutes
4. Check average tick time

**Acceptable Limits:**
- Average tick: < 0.5ms
- Max tick: < 5ms
- 99th percentile: < 2ms

**If exceeds limits:**
- Profile code
- Identify bottlenecks
- Optimize or cache

### 7.3 Large Colony Test

**Test with Large Colony:**

**Setup:**
- 20+ colonists
- 50+ crimes tracked
- 10+ open cases
- Multiple active punishments

**Metrics to Check:**
- FPS during normal gameplay
- Tick performance
- UI responsiveness
- Memory usage
- Save/load time

**Success Criteria:**
- ✅ No crashes
- ✅ Performance acceptable
- ✅ Save/load < 5 seconds
- ✅ Memory usage reasonable

---

## 8. Compatibility Testing

### 8.1 Mod Compatibility

**Test With Popular Mods:**

**Required:**
- ✅ HugsLib
- ✅ Real Fog of War

**Recommended:**
- [ ] Psychology
- [ ] Vanilla Expanded Framework
- [ ] Prison Labor
- [ ] Hospitality
- [ ] Combat Extended (if applicable)

**Test Procedure:**
1. Enable mod combination
2. Start new game
3. Play for 30 minutes
4. Check for conflicts
5. Test mod features interact correctly

**Common Conflicts:**
- Social system mods
- Prisoner management mods
- Combat overhauls

### 8.2 Ideology Integration

**Test With Ideology DLC:**

**Scenarios to Test:**
- Different ideologies (peaceful vs aggressive)
- Crime severity varies by ideology
- Punishment preferences respected
- Execution attitudes affect mood

**Success Criteria:**
- ✅ Works with Ideology enabled
- ✅ Works without Ideology
- ✅ Ideology affects crime severity
- ✅ Ideology affects punishment moods

---

## 9. Edge Case Testing

### 9.1 Pawn Death During Investigation

**Test Case:**
1. Start interrogation
2. Kill suspect mid-interrogation
3. Verify no crash
4. Verify case handled correctly

**Success Criteria:**
- ✅ No crash
- ✅ Job cancels cleanly
- ✅ Case marked as unresolved

### 9.2 Pawn Leaves Map

**Test Case:**
1. Open case against pawn
2. Have pawn leave map (caravan/banishment)
3. Verify case updated
4. Reload save
5. Verify references intact

**Success Criteria:**
- ✅ No null reference errors
- ✅ Case marked as inactive
- ✅ Data preserved

### 9.3 Rapid Crime Spam

**Test Case:**
1. Trigger 100 crimes rapidly (berserk colonist)
2. Check performance
3. Verify all crimes recorded
4. Check UI handles large lists

**Success Criteria:**
- ✅ All crimes recorded
- ✅ No performance collapse
- ✅ UI remains responsive

### 9.4 False Accusation Loop

**Test Case:**
1. Enable false accusations
2. Create scenario where innocent gets accused
3. Innocent gets convicted
4. Verify system doesn't loop

**Success Criteria:**
- ✅ False accusations possible
- ✅ Can be discovered through investigation
- ✅ No infinite loops

---

## 10. Regression Testing

### 10.1 After Code Changes

**Run This Checklist:**

- [ ] Basic crime recording works
- [ ] Witness detection works
- [ ] Cases created correctly
- [ ] UI displays correctly
- [ ] Save/load works
- [ ] No new errors in log

**If any fail → Fix before committing**

### 10.2 Before Release

**Complete Regression Suite:**

1. ✅ All functionality tests
2. ✅ All save/load tests
3. ✅ All performance tests
4. ✅ All compatibility tests
5. ✅ All edge case tests

**Release Criteria:**
- 0 critical bugs
- < 5 minor bugs (documented)
- All tests pass
- Documentation updated

---

## 11. Automated Testing (Optional)

### 11.1 Unit Tests

**Create NUnit Tests for:**

```csharp
[Test]
public void EvidenceCalculation_MultipleWitnesses_ReturnsHighStrength()
{
    // Arrange
    var witnesses = new List<Pawn> { witness1, witness2, witness3 };

    // Act
    float evidence = FogOfWarUtils.CalculateEvidenceStrength(location, map, witnesses);

    // Assert
    Assert.Greater(evidence, 0.7f);
}

[Test]
public void CrimeStateTransition_HiddenToSuspected_CreatesCase()
{
    // Arrange
    var crime = new Crime { state = CrimeVisibilityState.Hidden };

    // Act
    crime.TransitionToSuspected(witnesses);

    // Assert
    Assert.AreEqual(CrimeVisibilityState.Suspected, crime.state);
    Assert.IsNotNull(crime.associatedCase);
}
```

---

## 12. Bug Reporting from Testing

### When You Find a Bug

**Create Detailed Bug Report:**

```markdown
## Bug: [Short Description]

**Severity:** Critical / Major / Minor

**Steps to Reproduce:**
1. Step 1
2. Step 2
3. Step 3

**Expected:** What should happen
**Actual:** What actually happens

**Environment:**
- Mod Version: X.Y.Z
- RimWorld Version: 1.6.1234
- Other Mods: List

**Log:**
```
[Paste relevant log sections]
```

**Save File:** [Link if applicable]
```

---

## 13. Testing Tools

### Dev Mode Tools

**Enable Dev Mode:**
Options → Enable Development Mode → Restart

**Useful Dev Tools:**
- `T` - Debug actions menu
- `` ` `` - Console
- `Ctrl+Shift+D` - Debug settings
- Performance profiler

### Law & Order Debug Actions

**Location:** Source/Debug/DebugActions_LawAndOrder.cs

Law & Order provides 30+ debug actions organized into 7 categories for comprehensive testing of all implemented systems (Phases 0-6).

#### 13.1 Crime Generation (Phase 1 & 2)

**Category:** Law & Order - Crime

| Action | Type | Description |
|--------|------|-------------|
| **Create Hidden Crime (Theft)** | ToolMapForPawns | Creates a theft crime with no witnesses (stays Hidden) |
| **Create Assault (close witness)** | ToolMapForPawns | Creates assault that gets witnessed nearby (becomes Suspected) |
| **Create Murder** | ToolMapForPawns | Creates a murder crime with automatic witness detection |
| **Create Random Crime** | ToolMapForPawns | Randomly generates any of the 9 crime types |
| **Add Multiple Crimes (5)** | ToolMapForPawns | Quickly adds 5 different crimes to test multi-crime cases |

**Usage Example:**
```
1. Enable Dev Mode
2. Press T → "Law & Order - Crime"
3. Select "Create Hidden Crime (Theft)"
4. Click on a pawn
5. Check Justice tab - crime should be Hidden
```

**Testing Scenarios:**
- Create Hidden crime → Should NOT appear in Open Cases
- Create Assault with witness → Should appear as Suspected
- Add Multiple Crimes → Should create single case with 5 crimes

#### 13.2 Case Management (Phase 3)

**Category:** Law & Order - Cases

| Action | Type | Description |
|--------|------|-------------|
| **Open Justice Tab** | Action | Quick access to Justice UI |
| **Log All Active Cases** | Action | Prints all cases to console for debugging |

**Console Output Example:**
```
=== LAW AND ORDER CASE SUMMARY ===
Open Cases: 3
  - Case #1: Erin (2 crimes)
  - Case #2: Josh (4 crimes)
  - Case #3: Maria (1 crimes)
Convicted Cases: 1
  - Case #4: Tony (3 crimes)
Dismissed Cases: 0
```

#### 13.3 Punishment System (Phase 4)

**Category:** Law & Order - Punishment

| Action | Type | Description |
|--------|------|-------------|
| **Apply Imprisonment (15 days)** | ToolMapForPawns | Immediately assign 15-day imprisonment |
| **Apply Beating** | ToolMapForPawns | Immediately assign beating punishment |
| **Apply Execution** | ToolMapForPawns | Immediately assign execution |
| **Apply Exile** | ToolMapForPawns | Immediately assign exile |

**Testing Workflow:**
```
1. Create crimes for a pawn
2. Use "Apply Imprisonment (15 days)"
3. Check WorldComponent_PunishmentManager
4. Verify pawn gets imprisoned
5. Use speed 4, wait 15 days
6. Verify release after 15 days
```

**Verification:**
- Check pawn is actually imprisoned
- Check thoughts applied (ImprisonedForCrime)
- Check punishment status in Justice tab
- Check release occurs at correct time

#### 13.4 Investigation System (Phase 5)

**Category:** Law & Order - Investigation

| Action | Type | Description |
|--------|------|-------------|
| **Log Interrogation Furniture** | Action | Lists all designated interrogation tables and chairs on the map |

**Usage:**
```
1. Build vanilla tables and chairs in a room
2. Right-click furniture → "Designate for Interrogation"
3. Use "Log Interrogation Furniture" to verify
4. Console shows all designated furniture and locations
```

**Note:** Interrogation uses vanilla furniture with Comp_InterrogationTable/Chair added via designation. There are no special ThingDefs to spawn.

#### 13.5 Evidence System (Phase 6.2)

**Category:** Law & Order - Evidence

| Action | Type | Description |
|--------|------|-------------|
| **Spawn Blood Clue** | ToolMap | Places a blood stain clue |
| **Spawn Footprint Clue** | ToolMap | Places footprint evidence |
| **Spawn Tool Mark Clue** | ToolMap | Places tool mark evidence |
| **Spawn Random Clue** | ToolMap | Spawns random clue type (Blood/Footprint/ToolMark/DroppedItem/FabricScrap/Fingerprint) |
| **Spawn Crime Scene (w/ clues)** | ToolMap | Creates full crime scene with 2-3 random clues |

**Testing Evidence Workflow:**
```
1. Use "Spawn Crime Scene (w/ clues)" in open area
2. Clues spawn with links to random perpetrator
3. Assign colonist with Research priority
4. Colonist analyzes clues (Study work)
5. Check study progress bar
6. At 25%, 50%, 100% - revelations occur
7. Evidence points to linked perpetrator
```

**Clue Properties:**
- Each clue has `clueQuality` (0.5-1.0)
- Clues linked to specific perpetrator
- Study progress from 0% → 100%
- Progressive revelation at milestones
- Clues decay after 10 days

#### 13.6 Infiltration System (Phase 6.4)

**Category:** Law & Order - Infiltration

| Action | Type | Description |
|--------|------|-------------|
| **Add Hidden Identity** | ToolMapForPawns | Instructions for adding CompHiddenIdentity |
| **Reveal Identity (25%)** | ToolMapForPawns | Add 25% discovery progress to infiltrator |
| **Reveal Identity (100%)** | ToolMapForPawns | Fully reveal infiltrator's true identity |

**Testing Infiltrator System:**
```
1. Pawn needs CompHiddenIdentity (added via XML def)
2. Use "Reveal Identity (25%)" multiple times
3. Watch discovery progress increase
4. At 100%, dramatic reveal occurs
5. Infiltrator chooses reaction based on intelligence:
   - Low intel: FleeMap, FightToTheEnd
   - Med intel: FakeInnocence, AttemptBribery
   - High intel: ActivateAccomplices, TransmitIntelNow
```

**Note:** CompHiddenIdentity must be added to pawn's ThingDef, cannot be added at runtime.

#### 13.7 Comprehensive Testing (Phase 0-6)

**Category:** Law & Order - Testing

| Action | Type | Description |
|--------|------|-------------|
| **Create Full Test Scenario** | Action | Spawns criminal with 4 crimes + crime scene with clues |
| **Clear All Crimes & Cases** | Action | Resets all crime data for fresh testing |
| **Log Crime Statistics** | Action | Prints detailed statistics to console |

**Full Test Scenario Contents:**
```
Creates:
- 1 Criminal pawn with 4 crimes:
  - Theft (Hidden)
  - Assault (Suspected)
  - Property Destruction (Suspected)
  - Vandalism (Suspected)
- Crime scene near criminal with 3 clues:
  - Blood stain
  - Footprint
  - Fabric scrap
- Automatically opens Justice tab
```

**Crime Statistics Output:**
```
=== LAW AND ORDER STATISTICS ===
Total Crimes: 47
  - Hidden: 12
  - Suspected: 28
  - Convicted: 7
Open Cases: 15
Convicted Cases: 3
Dismissed Cases: 1
Crime Scene Clues: 8
```

### 13.8 Debug Actions Quick Reference

**Quick Testing Workflow:**

```mermaid
graph TD
    A[Enable Dev Mode] --> B[Create Full Test Scenario]
    B --> C[Open Justice Tab]
    C --> D[Review Cases]
    D --> E{Test What?}
    E -->|Crimes| F[Add Multiple Crimes]
    E -->|Evidence| G[Spawn Crime Scene]
    E -->|Punishment| H[Apply Punishment]
    E -->|Investigation| I[Spawn Interrogation]
    F --> J[Log Statistics]
    G --> J
    H --> J
    I --> J
    J --> K[Clear All Crimes]
    K --> A
```

**Common Testing Sequences:**

**Test Crime Detection:**
```
1. Create Hidden Crime
2. Check not in UI
3. Create Assault (witness)
4. Check appears in Open Cases
5. Log Statistics
```

**Test Case Management:**
```
1. Add Multiple Crimes (5)
2. Open Justice Tab
3. Verify single case, 5 crimes
4. Log All Active Cases
```

**Test Punishment Flow:**
```
1. Create Full Test Scenario
2. Select crimes in Justice tab
3. Click Convict
4. Apply Imprisonment
5. Verify execution
```

**Test Evidence:**
```
1. Spawn Crime Scene
2. Assign researcher
3. Watch clue analysis
4. Check revelations
5. Verify suspect linked
```

**Test Investigation:**
```
1. Build vanilla table and chairs in a room
2. Right-click → Designate for Interrogation
3. Log Interrogation Furniture to verify
4. Imprison suspect with crimes
5. Wait for warden to interrogate
6. Check confession reveals crimes
```

### 13.9 Console Commands

**Access Console:** Press `` ` `` (backtick) in Dev Mode

**Useful Commands:**
```
// No custom console commands yet
// Use Debug Actions instead (press T)
```

### Log Analysis

**Key Log Patterns:**

```
✅ Good:
[LawAndOrder] Crime recorded successfully
[LawAndOrder] Witness detection: 3 witnesses found
[LawAndOrder] Case #123 opened for pawn

⚠️ Warnings:
[LawAndOrder] FoW component not found, using fallback
[LawAndOrder] No witnesses found for crime

❌ Errors:
NullReferenceException in RecordCrime
Could not load type CrimeInstance
IndexOutOfRangeException in witness list
```

---

## 14. Testing Checklist Summary

### Pre-Release Checklist

**Build & Load:**
- [ ] Compiles without errors
- [ ] Mod loads without errors
- [ ] Dependencies work

**Core Features:**
- [ ] Crime recording works
- [ ] Witness detection works
- [ ] Cases created/amended correctly
- [ ] State transitions work
- [ ] Punishments execute

**Data Integrity:**
- [ ] Save/load works
- [ ] No data corruption
- [ ] References preserved

**Performance:**
- [ ] Acceptable FPS
- [ ] Reasonable tick time
- [ ] UI responsive

**Quality:**
- [ ] No errors in log
- [ ] All tests pass
- [ ] Documentation updated

---

## Conclusion

**Testing is critical for Law and Order's quality.**

Follow this guide to ensure:
- ✅ Features work correctly
- ✅ Data integrity maintained
- ✅ Performance acceptable
- ✅ User experience smooth

**When in doubt, test more thoroughly.**

**Questions?** See `Contributing-Guide.md` or ask in discussions.

Happy testing! 🧪
