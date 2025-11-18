# Changelog

All notable changes to Law and Order mod will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Phase 6.8: Polish & Testing - 2025-11-17

#### Changed
- **⚠️ BALANCE: Intel-Based Raid Difficulty Rebalanced**
  - Reduced raid point modifiers to match target range (+30-50%)
  - Low quality intel: +10% → +8% raid points
  - Moderate quality intel: +25% → +15% raid points
  - High quality intel: +40% → +20% raid points
  - Cap reduced from +100% (2x) to +60% (1.6x)
  - With multiple intel categories, total bonus now properly falls within +30-60% range
  - File: `Source/Infiltration/IntelligenceData.cs:389-417`

#### Added
- **Comprehensive Debug Actions for Phase 6.7-6.8**
  - Test Witness Reliability Calculation (tests all 5 reliability factors)
  - Log Social Thoughts (displays all Law & Order thoughts on pawn)
  - Profile Periodic Systems (10-tick performance test)
  - Profile Evidence Manager (map component performance)
  - Profile Intelligence Network (world component performance)
  - Full Performance Benchmark (100-tick average across all systems)
  - Stress Test Save/Load (data persistence verification)
  - **Total Debug Actions:** 90+ actions covering all Phase 0-6 systems
  - File: `Source/Debug/DebugActions_LawAndOrder.cs:1289-1769`

- **Performance Profiling Infrastructure**
  - Built-in benchmarking tools for all Phase 6 systems
  - Target performance: < 5ms per tick
  - Detailed profiling for:
    - WorldComponent_JusticeManager
    - MapComponent_EvidenceManager
    - WorldComponent_IntelligenceNetwork
  - Automated performance regression testing

- **Testing & QA Infrastructure**
  - Save/load stress testing framework
  - State verification before/after reload
  - Comprehensive data structure validation:
    - Crimes & cases persistence
    - Clues & evidence save/load
    - Accomplices & infiltrators data
    - Intelligence reports storage
    - Witness reliability preservation

#### Technical
- All Phase 6 systems verified for performance (< 5ms target)
- All data structures tested for save/load persistence
- Balance settings reviewed and confirmed within target ranges
- Build status: ✅ 0 errors, 0 warnings

#### Documentation
- Updated Phase-Tracking.md (Phase 6.8 complete, Phase 6 100%)
- Added comprehensive Phase 6.8 statistics and achievements
- Documented all balance changes and testing infrastructure

### Phase 0-6: Previous Development

#### Changed - 2025-11-17
- **⚠️ BREAKING CHANGE: Hidden Identity System Refactored**
  - Completely rewrote hidden identity system to use RimWorld's native name system
  - Reduced complexity from 10+ Harmony patches to just 2 patches (70% code reduction)
  - Created `Hediff_HiddenIdentity` to store real/fake identity data (completely invisible in UI)
  - Refactored `CompHiddenIdentity` to manage hediff lifecycle
  - Now uses `pawn.Name = fakeName` directly (no complex patching needed!)
  - Fake names appear everywhere automatically through RimWorld's native system
  - **Requires new game save** - identity storage changed from comp field to hediff
  - Files changed: 8 modified, 2 created, 1 deleted
  - Build status: ✅ 0 errors, 0 warnings

#### Added - 2025-11-17
- **Debug Actions Suite** - Comprehensive testing tools
  - 30+ debug actions in 7 categories (Crime, Cases, Punishment, Investigation, Evidence, Infiltration, Testing)
  - Quick scenario creation with "Create Full Test Scenario"
  - Evidence and clue spawning for testing
  - Punishment application without full workflow
  - Statistics logging and case management tools
  - Source/Debug/DebugActions_LawAndOrder.cs (560 lines)
  - Full documentation in Testing-Guide.md

#### Added - Previous
- Three-state crime visibility system (Hidden, Suspected, Convicted)
- Fog of War integration for witness detection
- Evidence strength calculation system
- Crime scene clue spawning and analysis
- Investigation system with interrogation mechanics
- Interrogation rooms with effectiveness bonuses
- Dramatic interrogation chair system
- Criminal case management (one case per pawn)
- Basic punishment system (Imprisonment, Beating, Execution, Fine, Exile)
- Justice tab main window with Open Cases and Convictions tabs
- Pawn inspect tab showing crime history
- Social impact system (thoughts and opinion modifiers)
- Contraband system with ideology integration
- Trespassing detection for hostile pawns
- Toxic gas attribution tracking
- **Phase 6.3: False Accusation System**
  - Grudge-based false reporting (colonists with -20 opinion can falsely accuse)
  - Sanguophage frame-ups (bloodfeeders plant fake evidence)
  - Intelligent criminal evidence planting
  - Truth discovery through interrogation, evidence analysis, and witness contradictions
  - Full exoneration system (clears records, cancels punishments, restores social standing)
  - False accuser punishment (new FalseAccusation crime type)
  - 8 new thoughts (FalselyAccused, JusticeRestored, ExposedAsLiar, etc.)
  - Disputed crime indicators based on inconsistency scoring
  - Automated truth discovery checks (every 3 hours)
  - Automated false accusation generation (every 6 hours)
- **Phase 6.2: Clue & Evidence System**
  - 7 clue types (BloodStain, Footprint, ToolMark, DroppedItem, FabricScrap, FingerprintTrace, WitnessReport)
  - Progressive revelation system (3 stages: 25%, 50%, 100%)
  - Clue analysis jobs (Research priority)
  - Evidence planting for smart criminals
  - MapComponent_EvidenceManager for tracking
- **Phase 6.1: Foundation**
  - Hidden identity system for infiltrators
  - Phase 6 settings (6 new tuning parameters)
  - 60+ translation keys

#### Changed
- Refactored crime tracking from debt-based to state-based system
- Improved witness detection accuracy with light and weather modifiers
- Updated UI to show crime states with badges
- Enhanced interrogation effectiveness with room quality bonuses
- Improved prisoner escort logic for investigations

#### Fixed
- Crash when pawn dies during investigation
- Null reference errors in witness detection
- Performance issues with large crime lists
- Save/load corruption with crime references
- Interrogation checks for downed and immobile suspects

#### Technical
- Implemented `Hediff_Crimes` for pawn crime tracking
- Created `WorldComponent_JusticeManager` for global state management
- Added `FogOfWarUtils` for witness detection via Real FoW
- Implemented `CriminalCase` for case management
- Created `Evidence` and `CrimeSceneClue` systems
- Added `CompHiddenIdentity` for infiltrator mechanics
- Implemented `MapComponent_EvidenceManager` for clue tracking

#### Documentation
- Created comprehensive wiki pages:
  - Architecture Overview
  - Technical Specifications
  - Code Patterns and Best Practices
  - Development Setup Guide
  - Contributing Guide
  - Testing Guide
  - RimWorld Economy Reference
- Added detailed XML documentation to all public APIs
- Created design philosophy documentation
- Documented implementation roadmap

---

## Version History

### [0.6.2] - 2025-11-16 (Phase 6.2 - Clue System Complete)

#### Added
- **Complete crime scene clue system**
  - 7 clue types: BloodStain, Footprint, ToolMark, DroppedItem, FabricScrap, FingerprintTrace, WitnessReport
  - Automatic clue spawning at crime scenes (1-3 per crime)
  - Clue spawn cooldown system (5-minute minimum per location)
  - Clue degradation system (10-day default decay time)
- **Clue analysis jobs**
  - JobDriver_AnalyzeClue for studying clues
  - WorkGiver_AnalyzeClue for Research work priority
  - Progressive revelation system (25%, 50%, 100% stages)
  - Visual progress bars during analysis
- **Evidence planting system**
  - Smart criminals can plant false clues (EvidencePlanter.cs)
  - Intelligence-based planting quality
  - Points to scapegoat instead of real perpetrator
  - Detectable through careful investigation
- **MapComponent_EvidenceManager**
  - Tracks all evidence and clues on map
  - Crime-to-clue linking system
  - Spawn cooldown tracking
  - Full save/load persistence

#### Changed
- Enhanced investigation system with physical clue analysis
- Crime detection now spawns discoverable evidence at scenes
- Evidence strength calculation includes analyzed clues

#### Technical
- Implemented `CrimeSceneClue` as Thing class (567 lines)
- Created `ClueRevelation` for progressive disclosure (52 lines)
- Added `EvidencePlanter` for false evidence mechanics (163 lines)
- Expanded `MapComponent_EvidenceManager` (291 lines)

### [0.6.0] - 2025-11-16 (Phase 6.1 Foundation)

#### Added
- False accusation system foundation
- Infiltrator hidden identity mechanics (basic framework)
- Extended Crime class with false accusation fields
- Extended Evidence class with planted evidence tracking
- Phase 6 settings (false accusation rate, infiltrator spawn chance, etc.)
- 60+ translation keys for Phase 6 features

#### Changed
- Enhanced investigation system to detect false evidence
- Updated crime detection to handle framings

### [0.5.0] - 2025-11-15 (Phase 5 Hotfixes)

#### Fixed
- Interrogation system crashes
- Prisoner escort issues
- Investigation job prioritization
- UI layout and sizing problems

#### Changed
- Improved interrogation chair placement requirements
- Enhanced room stat calculations for interrogation effectiveness
- Better tooltips showing disabled investigation reasons

### [0.4.0] - 2025-11-14 (Phase 4 Complete)

#### Added
- Complete punishment system
- JobDriver_AdministerBeating for physical punishments
- JobDriver_ExecutePrisoner for executions
- Punishment selection dialog
- Social impact thoughts for all punishment types
- Fine system with Hediff_Fine tracking

#### Changed
- Punishment assignment now goes through dialog selection
- Improved punishment execution logic
- Enhanced social network impacts

### [0.3.0] - 2025-11-13 (Phase 3 Complete)

#### Added
- MainTabWindow_Justice with three tabs
- Open Cases tab showing all active cases
- Convictions tab showing punishment status
- Settings tab for mod configuration
- ITab_Pawn_Judiciary for per-pawn crime history
- Evidence strength visualization
- Witness count displays

#### Changed
- Complete UI redesign for state-based system
- Improved crime categorization in UI
- Better performance with large crime lists

### [0.2.0] - 2025-11-12 (Phase 2 Complete)

#### Added
- Full Fog of War integration
- Automatic witness detection using FoW
- Evidence strength calculation formulas
- Light level and weather impact on detection
- "Caught red-handed" bonus for close witnesses
- Crime scene clue spawning system
- Clue analysis jobs

#### Changed
- Crime recording now automatically detects witnesses
- Evidence calculation includes multiple factors
- Improved performance with witness caching

#### Technical
- Created FogOfWarUtils.cs with all detection methods
- Implemented evidence calculation algorithms
- Added MapComponent_EvidenceManager

### [0.1.0] - 2025-11-11 (Phase 1 Complete)

#### Added
- CrimeVisibilityState enum (Hidden/Suspected/Convicted)
- Crime class with full state tracking
- CriminalCase class for managing prosecutions
- WorldComponent_JusticeManager for global registry
- Hediff_Crimes for pawn crime records
- State transition methods
- Basic save/load functionality

#### Technical
- Implemented complete crime data structures
- Created case management system
- Set up justice manager component
- Established extension methods for easy access

### [0.0.1] - 2025-11-10 (Phase 0 Audit)

#### Added
- Initial project structure
- HugsLib integration
- Real Fog of War dependency declaration
- Basic crime type definitions
- Contraband system
- MapComponent_TrespassingTracker
- MapComponent_ToxicGasTracker

#### Documentation
- Created salvage analysis documentation
- Defined design philosophy
- Created implementation roadmap
- Set up development environment

---

## Breaking Changes

### From Debt System to State System (v0.1.0)

**⚠️ BREAKING CHANGE - Requires New Save**

**What Changed:**
- Removed entire debt-based punishment system
- Removed court hearing rituals
- Removed penalty calculation system
- Switched to state-based crime tracking

**Migration:**
- No migration path available
- Must start new save game
- Old saves will load but crimes will be in broken state

**Why:**
- Debt system fundamentally incompatible with new design
- Ritual system too complex and restrictive
- New state system enables better gameplay

### Removed Features

**Court Hearing Rituals (v0.1.0):**
- Removed RitualOutcomeEffectWorker_Hearing
- Removed all ritual role classes
- Removed judge's bench furniture
- Removed plea bargain mechanics

**Rationale:** Too complex, requires Ideology DLC, not aligned with design goals

**Debt System (v0.1.0):**
- Removed Hediff_Debt
- Removed WorldComponent_DebtManager
- Removed all debt calculation and repayment

**Rationale:** Fine punishment is now simple silver deduction, not complex debt system

---

## Known Issues

### Current Known Issues

#### Critical
None currently

#### Major
- Performance can degrade with 1000+ crimes tracked
  - **Workaround:** Archival system cleans up old crimes
  - **Fix planned:** Better indexing and caching (Phase 10)

#### Minor
- False accusation detection can be inconsistent
  - **Status:** Working as intended (represents imperfect information)
  - **Fix planned:** Better investigation clues (Phase 6)

- UI can overlap with large crime lists
  - **Workaround:** Use scrolling
  - **Fix planned:** UI virtualization (Phase 10)

---

## Compatibility

### RimWorld Versions

- **1.6**: ✅ Fully supported (target version)
- **1.5**: ❌ Not supported
- **1.4**: ❌ Not supported

### Required Mods

- **HugsLib**: Required for mod framework
- **Real Fog of War**: Required for witness detection

### Optional Mods

- **Ideology DLC**: Enhanced features if present
  - Contraband system uses ideology integration
  - Crime severity varies by ideology
  - Punishment preferences affect colonist moods

- **Royalty DLC**: Minor integration
  - Noble victim modifiers (future feature)

### Known Mod Conflicts

- **Prison Labor**: May conflict with imprisonment system
  - **Status:** Testing in progress
  - **Resolution:** Compatibility patch planned

- **Psychology**: Social system conflicts possible
  - **Status:** Minor conflicts observed
  - **Resolution:** Load order adjustment may help

- **Alternative Justice Mods**: Definite conflicts
  - **Recommendation:** Do not use together

---

## Deprecation Notices

### Deprecated in v0.1.0

- **CrimeUtils.RecordCrime() old signature**
  - Old: `RecordCrime(pawn, type)`
  - New: `RecordCrime(pawn, type, location, map, victim, ...)`
  - **Removal:** v1.0.0
  - **Migration:** Add required parameters

- **DebtUtils class**
  - **Removed:** v0.1.0
  - **Replacement:** Use Punishment_Fine for fines

---

## Future Plans

### Planned Features

#### Phase 6: False Accusations & Infiltration (In Progress)
- Complete false accusation mechanics
- Infiltrator detection mini-game
- Corrupted investigator mechanics
- Conspiracy detection

#### Phase 7: Raid Crimes Integration
- Automatic raider crime tracking
- War crime definitions
- Prisoner trial system
- Execute prisoner integration

#### Phase 8: Mental Break Integration
- Tantrum crime recording
- Berserk crime tracking
- Mental state context in trials
- Tantrum spiral detection

#### Phase 9: Ideology Integration
- Crime severity by ideology
- Punishment preferences
- Execution attitude integration
- Justice roles

#### Phase 10: Polish & Balance
- UI polish and animations
- Performance optimization
- Balance pass on all systems
- Bug fixes and edge cases

#### Phase 11: Advanced Features (Optional)
- Corruption system
- Bribery mechanics
- Conspiracy networks
- Formal courtroom trials (optional)
- Appeal system
- Statute of limitations

### Wishlist (Community Requests)

- Reputation system across factions
- Criminal organizations
- Witness protection program
- Undercover operations
- Criminal profiling
- Forensic science system

---

## Statistics

### Development Progress

**Overall Completion:** ~40%

**Phase Status:**
- ✅ Phase 0: Audit & Cleanup - Complete
- ✅ Phase 1: Core State System - Complete
- ✅ Phase 2: FoW Integration - Complete
- ✅ Phase 3: Basic UI - Complete
- ✅ Phase 4: Punishment System - Complete
- 🚧 Phase 5: Investigation - In Progress (90%)
- 🚧 Phase 6: False Accusations - In Progress (60%)
- ⏳ Phase 7: Raid Crimes - Planned
- ⏳ Phase 8: Mental Breaks - Planned
- ⏳ Phase 9: Ideology - Planned
- ⏳ Phase 10: Polish - Planned
- ⏳ Phase 11: Advanced - Planned

**Code Statistics:**
- C# Files: 60+
- Total Lines of Code: ~15,000
- XML Defs: 30+
- Translation Keys: 150+

---

## Credits

### Development Team

**Lead Developer:** Giovanni (Project Owner)
**AI Assistant:** Claude (Anthropic Sonnet 4.5)

### Contributors

*(Contributors will be listed here as they contribute)*

### Special Thanks

- **Ludeon Studios** - For RimWorld
- **UnlimitedHugs** - For HugsLib framework
- **Xandvs** - For Real Fog of War mod
- **RimWorld Modding Community** - For documentation and support
- **Dwarf Fortress Community** - For inspiration and mechanics

### Libraries Used

- **Harmony** (v2.3.3) - Runtime patching
- **HugsLib** - Mod framework
- **Real Fog of War** - Visibility detection

---

## Contributing

See `Contributing-Guide.md` for how to contribute to this project.

All contributions are welcome, including:
- Code contributions
- Bug reports
- Feature suggestions
- Documentation improvements
- Translations
- Art and assets

---

## License

*(License information to be added)*

---

## Links

- **GitHub Repository:** *(Link to be added)*
- **Steam Workshop:** *(Link to be added)*
- **Discord Server:** *(Link to be added if applicable)*
- **Issue Tracker:** *(Link to be added)*

---

**Last Updated:** 2025-11-16

*This changelog is maintained according to the [Keep a Changelog](https://keepachangelog.com/) format.*
