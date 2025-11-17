# Implementation Roadmap

## Overview

This document provides the complete development roadmap from foundation cleanup through public release and beyond.

**Total Estimated Time**: 20-24 weeks for public release

## Development Philosophy

**Incremental Phases**:
- Test and validate each phase before moving forward
- No backward compatibility during development
- New game save required for major updates
- Active development prioritized over stability

**Quality Focus**:
- Polish and balance before adding more features
- Community feedback integrated early (alpha/beta)
- Comprehensive testing at each milestone
- Documentation updated with each phase

## Completed Phases

### ✅ Phase 0: Foundation Cleanup (COMPLETE)
**Duration**: 1 week
**Completed**: November 13, 2025

**Objective**: Remove incompatible legacy systems and prepare for state-based architecture.

**What Was Removed** (37 files, ~10,217 lines):
- Debt system (Hediff_Debt, DebtUtils, WorldComponent_DebtManager)
- Penalty calculation system
- Court hearing ritual system (12 ritual files)
- Related thoughts, alerts, and UI dialogs

**What Was Preserved**:
- Crime tracking core (Hediff_Crimes)
- Contraband detection
- Crime recording utilities
- UI framework

**Breaking Change**: Requires new game save

---

### ✅ Phase 1: Core State System (COMPLETE)
**Duration**: 2 weeks
**Completed**: November 13, 2025

**Objective**: Implement three-state crime visibility (Hidden/Suspected/Convicted).

**Deliverables**:
- CrimeVisibilityState enum
- Crime class extensions with state tracking
- CriminalCase class for case management
- JusticeManager WorldComponent
- One case per pawn system
- State transition methods
- Save/load support

**Files**: 4 new C# classes, 594 lines

---

### ✅ Phase 2: Fog of War Integration (COMPLETE)
**Duration**: 2 weeks
**Completed**: November 13, 2025

**Objective**: Integrate witness detection using Real Fog of War.

**Deliverables**:
- FoW API integration
- Witness detection system
- Evidence strength calculation
- Automatic Hidden/Suspected determination
- All 9 crime types integrated
- Fallback for missing FoW

**Files**: 1 utility class (FogOfWarUtils.cs), 257 lines

**Testing**: All crime types verified with FoW

---

### ✅ Phase 3: Basic UI Implementation (COMPLETE)
**Duration**: 2 weeks
**Completed**: November 13, 2025

**Objective**: Create Justice tab showing Open Cases and Convictions.

**Deliverables**:
- MainTabWindow_Justice with three tabs
- Open Cases tab with case list
- Case details display with multi-select
- Convictions tab
- Settings tab (god mode only)
- ITab_Pawn_Judiciary rebuild
- 35+ localization keys

**Files**: 2 UI classes (950 lines), 1 XML translation file

---

### ✅ Phase 4: Conviction & Punishment System (COMPLETE)
**Duration**: 2 weeks
**Completed**: November 14, 2025

**Objective**: Implement conviction workflow and punishment assignment.

**Deliverables**:
- 5 punishment types (Imprisonment, Fine, Beating, Execution, Exile)
- Punishment selection dialog
- Conviction workflow
- Social impact system (12 mood effects)
- Auto-convict red-handed feature
- Punishment execution systems

**Files**: ~2,455 lines of code

---

### ✅ Phase 5: Investigation & Interrogation (COMPLETE)
**Duration**: 1 week
**Completed**: November 16, 2025

**Objective**: Implement investigation mechanics to reveal Hidden crimes.

**Deliverables**:
- Theatrical interrogation system with 9 dramatic actions
- Prisoner escort mechanics
- Social skill-based confession system
- Hidden crime revelation
- Room quality effects
- Speech interactions in social log

**Files**: 450 lines of code

---

## Current Phase

### 🚧 Phase 6: False Accusations & Infiltration (IN DESIGN)
**Duration**: 4-6 weeks (estimated)
**Status**: Design complete, implementation not started

**Objective**: Implement DF-style false accusations and infiltrator systems.

**Major Systems**:

1. **Hidden Identity System**
   - Sanguophages hide bloodfeeder gene
   - Infiltrators use fake names/backstories
   - Discovery progress (0-100%)
   - Dramatic reveal events

2. **Clue & Evidence System**
   - Physical clues at crime scenes
   - Study/analysis mechanics
   - Progressive revelation
   - Evidence planting

3. **Intelligence Gathering**
   - Colony defense scanning
   - Wealth, schedule, layout intel
   - Transmission on departure
   - Intel-based harder raids

4. **False Accusation System**
   - Grudge-based false reports (12% chance)
   - Vampire frame-ups
   - Truth discovery mechanics

5. **Social Manipulation**
   - Mood-based accomplice recruitment
   - Sabotage during raids
   - Network corruption

6. **Witness Reliability**
   - Distance/lighting affect accuracy
   - Relationship bias
   - Intelligence modifiers

**Design Document**: [Phase 6 Blueprint](Phase-6-Blueprint)

**Estimated Files**: 15+ new C# classes, 2,000+ lines

---

## Future Phases

### Phase 7: Raid Crimes & Prisoner System
**Duration**: 2 weeks (estimated)
**Status**: Not started

**Objective**: Track raider crimes and integrate with prisoner trials.

**Features**:
- Automatic raid crime detection
- Prisoner trial system
- War crime definitions
- Execution integration
- Batch conviction for raiders

### Phase 8: Mental Break Integration
**Duration**: 1 week (estimated)
**Status**: Not started

**Objective**: Integrate crimes with mental break system.

**Features**:
- Tantrum crime recording
- Berserk attack tracking
- Mental state context (mitigating factor)
- Tantrum spiral detection

### Phase 9: Ideology Integration
**Duration**: 1 week (estimated)
**Status**: Not started

**Objective**: Crime severity and punishment based on Ideology.

**Features**:
- Ideology crime severity modifiers
- Punishment type preferences
- Execution attitude integration
- Justice role assignment by ideology

### Phase 10: Polish & Balance
**Duration**: 2-3 weeks (estimated)
**Status**: Not started

**Objective**: Polish UI, balance systems, fix bugs, optimize.

**Focus Areas**:
- UI polish (icons, animations, tooltips)
- Performance optimization
- Balance passes (crime detection, punishments, social impact)
- Bug fixing
- Documentation
- Compatibility testing
- Localization
- Full playthrough testing (100+ days)

### Phase 11: Advanced Features (OPTIONAL)
**Duration**: 2-4 weeks (estimated)
**Status**: Not started

**Objective**: Implement optional advanced DF features.

**Features** (all optional, toggleable):
- Corruption system (bribery, corrupted officials)
- Conspiracy & intrigue networks
- Courtroom building and trial system
- Appeal system
- Statute of limitations

---

## Milestone Schedule

### Minimum Viable Product (MVP)
**Estimated Time**: 8-12 weeks
**Includes**: Phases 0-4
**Features**:
- Crime state system
- FoW witness detection
- Basic UI
- Conviction and punishment
**Release**: Alpha testing

### Feature Complete
**Estimated Time**: 16-20 weeks
**Includes**: Phases 0-9
**Features**:
- Full investigation system
- False accusations
- Raid crimes
- Mental break integration
- Ideology integration
**Release**: Beta testing

### Public Release
**Estimated Time**: 20-24 weeks
**Includes**: Phases 0-10
**Features**:
- All core features
- Polished UI
- Balanced gameplay
- Complete documentation
**Release**: 1.0 on Steam Workshop

### Post-Release
**Estimated Time**: Ongoing
**Includes**: Phase 11+
**Features**:
- Advanced features
- Community requests
- Bug fixes
- Balance updates
**Release**: 1.1, 1.2, etc.

---

## Development Workflow

### Per-Phase Process

1. **Design**
   - Write technical specification
   - Create data structure diagrams
   - Plan integration points
   - Document testing scenarios

2. **Implementation**
   - Code new systems
   - Update existing systems
   - Add localization keys
   - Write XML documentation

3. **Testing**
   - Unit test new features
   - Integration test with previous phases
   - Edge case testing
   - Performance profiling

4. **Documentation**
   - Update wiki pages
   - Add code comments
   - Create user guides
   - Update changelog

5. **Review**
   - Code review (if team)
   - Community feedback (if public)
   - Balance adjustments
   - Bug fixes

---

## Success Metrics

### Technical Metrics
- No save corruption bugs
- Load time < 2 seconds with 100 crimes
- UI framerate > 30 FPS
- Memory usage < 100 MB
- No infinite loops or deadlocks

### Gameplay Metrics
- Players report engaging investigation gameplay
- False accusation rate 5-15%
- Conviction rate 60-80% of Suspected crimes
- Tantrum spiral prevention possible
- Punishment feels appropriately severe

### Community Metrics
- Positive Steam reviews (>80%)
- Active user base
- Community stories and emergent narratives
- Mod compatibility maintained
- Regular updates addressing feedback

---

## Risk Mitigation

### Save Corruption
- **Risk**: High
- **Mitigation**: Extensive save/load testing, backup saves, validation, documentation

### Performance Degradation
- **Risk**: Medium
- **Mitigation**: Profile early, optimize critical paths, cache data, test large colonies

### Balance Issues
- **Risk**: High
- **Mitigation**: Extensive playtesting, community feedback, iterative balance, customization settings

### Compatibility Breaks
- **Risk**: Medium
- **Mitigation**: Monitor RimWorld updates, test with popular mods, provide patches, document incompatibilities

### Scope Creep
- **Risk**: High
- **Mitigation**: Stick to roadmap, mark features as "Phase 11+", MVP focus, community features post-release

---

## Version Control Strategy

**Branch Structure**:
- `master` - Stable releases
- `phase-0-foundation` - Current development (Phase 0-5 complete)
- `phase-6-dev` - Phase 6 development (when started)
- Feature branches for specific systems

**Commit Strategy**:
- Clear commit messages describing changes
- Reference phase and feature in commits
- Tag releases (v0.1-alpha, v1.0, etc.)
- Maintain changelog

---

## Community Engagement

**Development Log**:
- Weekly progress updates
- Screenshot/video demonstrations
- Discord/forum engagement
- GitHub Discussions

**Release Strategy**:
1. **Alpha** (Phases 0-4): Private testing with small group
2. **Beta** (Phases 0-9): Public testing on Steam Workshop
3. **Release Candidate** (Phase 10): Final testing before release
4. **1.0 Public Release**: Full launch
5. **Post-Release** (Phase 11+): Ongoing updates and features

---

**See also**:
- [Current Status](Current-Status) - What's implemented now
- [Phase Tracking](Phase-Tracking) - Detailed phase completion
- [Contributing Guide](Contributing-Guide) - How to contribute
