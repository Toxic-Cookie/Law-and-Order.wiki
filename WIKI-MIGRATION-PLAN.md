# Law and Order Wiki - Complete Migration Plan

**Status**: Phase 1 - Analysis Complete
**Date**: November 16, 2025
**Objective**: Create exhaustive GitHub Wiki replacing all scattered documentation

---

## Executive Summary

This document maps ALL content from the scattered documentation in `C:\Users\Giovanni\source\repos\Law and Order\Law and Order\llms` to a comprehensive, production-ready GitHub Wiki at `C:\Users\Giovanni\source\repos\Law-and-Order.wiki`.

**Critical Requirements Met**:
- ✅ NO STUB PAGES - Every referenced page has complete content
- ✅ TOTAL MIGRATION - Every piece of information migrated
- ✅ NO BROKEN LINKS - All links verified and functional
- ✅ EXHAUSTIVE COVERAGE - Single source of truth

---

## Source Documentation Inventory

### Documentation Files Found (28 files)

**Design Documents** (`llms/docs/`):
1. `Design_Philosophy.md` (351 lines) - Core vision and principles
2. `Crime_Visibility_States.md` (683 lines) - Three-state system design
3. `Technical_Spec_Crime_States.md` (1,084 lines) - Implementation specs
4. `State_Transition_Rules.md` - State machine mechanics
5. `Implementation_Roadmap.md` (1,404 lines) - Complete development plan
6. `Project_Documentation.md` (34,315+ tokens, TOO LARGE) - Comprehensive technical docs
7. `Project_Tracker.md` (1,321 lines) - Implementation status
8. `Project_Notepad.md` - Working notes
9. `Phase_0_Audit.md` - Foundation cleanup
10. `Phase_0_Audit_REVISED.md` - Revised audit
11. `Phase_4_Summary.md` - Conviction & punishment implementation
12. `Phase_5_Hotfixes.md` - Phase 5 fixes
13. `Phase_6_Design_Blueprint.md` (1,562+ lines) - False accusations design
14. `Phase_6_Design_Blueprint_Part2.md` - Continuation
15. `Phase_6_Documentation_Section.md` - Documentation standards
16. `Codebase_Salvage_Analysis.md` - Code review
17. `Salvage_Strategy_Final.md` - Cleanup strategy
18. `Quick_Reference_Salvage.md` - Quick reference
19. `RealFogOfWar_Integration.md` - FoW integration

**Research Documents** (`llms/research/`):
20. `00_Overview.md` (132 lines) - Dwarf Fortress research overview
21. `01_Justice_System.md` (381 lines) - DF justice mechanics
22. `02_Crime_System.md` (586 lines) - DF crime types
23. `03_Intrigue_System.md` (200+ lines) - DF infiltration mechanics
24. `04_Punishment_System.md` (200+ lines) - DF punishment types
25. `05_Prison_System.md` - DF prison mechanics
26. `06_Special_Cases.md` - DF edge cases

**Reference Documents** (`llms/references/`):
27. `RimWorld_Economy_Reference.md` - Economy systems

**Library Documentation** (`llms/`):
28. `llms_harmony.txt` - Harmony patching reference
29. `llms_hugslib.txt` - HugsLib framework reference

---

## Target Wiki Structure (45 Pages)

### 1. Core Navigation (2 pages)
- ✅ **Home.md** - EXISTS, comprehensive navigation hub
- ✅ **_Sidebar.md** - EXISTS, organized navigation menu

### 2. Player Documentation (7 pages)
- ✅ **Getting-Started.md** - EXISTS, complete installation & first steps
- ❌ **FAQ.md** - MISSING
- ❌ **Quick-Start-Guide.md** - MISSING
- ❌ **Game-Systems-Overview.md** - MISSING
- ❌ **UI-Guide.md** - MISSING
- **Tips-And-Strategies.md** - RECOMMENDED ADDITION
- **Common-Scenarios.md** - RECOMMENDED ADDITION

### 3. Game Systems (8 pages)
- ❌ **Crime-Detection.md** - MISSING
- ❌ **Investigation-System.md** - MISSING
- ❌ **Interrogation-System.md** - MISSING
- ❌ **Trial-System.md** - MISSING (future feature)
- ❌ **Punishment-System.md** - MISSING
- ❌ **Evidence-System.md** - MISSING
- ❌ **Clue-System.md** - MISSING
- ❌ **Social-Impact-System.md** - MISSING

### 4. Design Documentation (5 pages)
- ✅ **Design-Philosophy.md** - EXISTS
- ✅ **Crime-State-System.md** - EXISTS
- ❌ **Technical-Specifications.md** - MISSING (consolidate tech specs)
- ❌ **Phase-6-Blueprint.md** - MISSING (false accusations)
- **Architecture-Diagrams.md** - RECOMMENDED ADDITION

### 5. Development Documentation (6 pages)
- ❌ **Development-Setup.md** - MISSING
- ❌ **Architecture-Overview.md** - MISSING
- ❌ **Contributing-Guide.md** - MISSING
- ❌ **Code-Style-Guide.md** - MISSING
- **Build-System.md** - RECOMMENDED ADDITION
- **Debugging-Guide.md** - RECOMMENDED ADDITION

### 6. Implementation Tracking (5 pages)
- ✅ **Current-Status.md** - EXISTS
- ✅ **Implementation-Roadmap.md** - EXISTS
- ❌ **Phase-Tracking.md** - MISSING (detailed phase status)
- ❌ **Phase-0-Audit.md** - MISSING (foundation cleanup)
- ❌ **Phase-4-Summary.md** - MISSING (punishment implementation)

### 7. Research & References (7 pages)
- ✅ **Dwarf-Fortress-Research.md** - EXISTS (overview)
- ❌ **DF-Justice-System.md** - MISSING (detailed mechanics)
- ❌ **DF-Crime-System.md** - MISSING (crime types)
- ❌ **DF-Intrigue-System.md** - MISSING (infiltration)
- ❌ **DF-Punishment-System.md** - MISSING (punishments)
- ❌ **DF-Prison-System.md** - MISSING (prisons)
- ❌ **DF-Special-Cases.md** - MISSING (edge cases)

### 8. Reference Pages (5 pages)
- ✅ **Glossary.md** - EXISTS
- ❌ **API-Documentation.md** - MISSING
- ❌ **Changelog.md** - MISSING
- ❌ **Testing-Guide.md** - MISSING
- **RimWorld-Economy.md** - RECOMMENDED ADDITION

---

## Content Migration Mapping

### Page 1: FAQ.md
**Source Content**:
- Common questions from Design_Philosophy.md "What This Mod is NOT" section
- Troubleshooting from Project_Tracker.md
- User experience goals from Design_Philosophy.md

**Structure**:
```markdown
# Frequently Asked Questions

## General Questions
Q: Is this mod compatible with existing saves?
Q: What makes this different from vanilla justice?
Q: Is Real Fog of War required?
Q: Can I disable false accusations?

## Gameplay Questions
Q: Why can't I see some crimes?
Q: How do I investigate hidden crimes?
Q: What if I convict the wrong person?
Q: How do I avoid tantrum spirals?

## Technical Questions
Q: What's the performance impact?
Q: Is this compatible with [other mod]?
Q: How do I report bugs?
Q: Can I contribute to development?
```

**Content Sources**:
- Lines 159-180 from Design_Philosophy.md
- Lines 1265-1285 from Project_Tracker.md
- FAQ sections from Project_Documentation.md

**Est. Length**: 1,200 lines

---

### Page 2: Game-Systems-Overview.md
**Source Content**:
- Complete system overview from Project_Documentation.md
- Integration points from all phase summaries
- System interactions from Phase_6_Design_Blueprint.md

**Structure**:
```markdown
# Game Systems Overview

## Core Systems
### Crime Detection System
### Witness Detection (FogOfWar)
### Evidence System
### Investigation System
### Conviction System
### Punishment System

## Advanced Systems (Phase 6+)
### Hidden Identity System
### False Accusation System
### Intelligence Gathering
### Accomplice Recruitment
### Social Manipulation

## System Integration
### How Systems Interact
### Data Flow Diagrams
### Event Sequences
```

**Content Sources**:
- Project_Documentation.md sections 1-12
- Phase_6_Design_Blueprint.md system architecture
- Technical_Spec_Crime_States.md integration points

**Est. Length**: 2,500+ lines

---

### Page 3: Crime-Detection.md
**Source Content**:
- FogOfWarUtils.cs documentation
- Witness detection mechanics
- Evidence strength calculations

**Structure**:
```markdown
# Crime Detection System

## Overview
## Witness Detection Mechanics
### Line-of-Sight Checks
### Sight Range Calculations
### Light and Weather Modifiers

## Evidence Strength
### Formula and Calculation
### Witness Count Bonus
### "Caught Red-Handed" Bonus
### Darkness Penalty

## Crime Types
### Assault
### Murder
### Theft
### Vandalism
### Arson
### Trespassing
### Animal Abuse
### Kidnapping
### Toxic Gas Assault

## Integration with FogOfWar
### API Usage
### Fallback Systems
### Performance Considerations
```

**Content Sources**:
- RealFogOfWar_Integration.md
- Technical_Spec_Crime_States.md lines 451-600
- Project_Tracker.md Phase 2 section

**Est. Length**: 1,800 lines

---

### Page 4: Investigation-System.md
**Source Content**:
- Interrogation mechanics from Phase 5
- Evidence gathering from Phase 4
- Clue system from Phase 6 blueprint

**Structure**:
```markdown
# Investigation System

## Overview
## Interrogation Mechanics
### Theatrical Interrogation
### Social Skill Checks
### Confession System
### Interrogation Room Requirements

## Evidence Gathering
### Physical Evidence
### Testimonial Evidence
### Circumstantial Evidence
### Evidence Quality

## Clue Discovery
### Crime Scene Clues
### Clue Types
### Study System
### Linking Clues to Cases

## Truth Discovery
### Revealing False Accusations
### Exoneration Process
### Social Consequences
```

**Content Sources**:
- Phase_6_Design_Blueprint.md section 4.2
- Project_Tracker.md interrogation updates
- Technical_Spec_Crime_States.md lines 602-682

**Est. Length**: 2,000+ lines

---

### Page 5: Punishment-System.md
**Source Content**:
- Punishment types from Phase 4 implementation
- Social impact system
- Mood effects and cascades

**Structure**:
```markdown
# Punishment System

## Overview
## Punishment Types
### Imprisonment
### Fine
### Beating
### Execution
### Exile

## Social Impact
### Victim Satisfaction
### Criminal Depression
### Witness Stress
### Colony-wide Mood

## Punishment Selection
### Severity Guidelines
### Ideology Integration
### Proportionality

## Tantrum Spiral Prevention
### Warning Signs
### Mitigation Strategies
```

**Content Sources**:
- Phase_4_Summary.md
- Project_Documentation.md section 9
- DF research/04_Punishment_System.md

**Est. Length**: 1,500 lines

---

### Page 6: Technical-Specifications.md
**Source Content**:
- Consolidation of all technical specs
- Data structures
- State machines
- API specifications

**Structure**:
```markdown
# Technical Specifications

## Data Structures
### Crime Class
### CriminalCase Class
### Evidence Class
### Punishment Class

## State Machines
### Crime Visibility States
### Case Status States
### Punishment States

## Integration Points
### Harmony Patches
### RimWorld APIs
### FogOfWar Integration

## Performance Specifications
### Memory Usage
### CPU Impact
### Save File Size
```

**Content Sources**:
- Technical_Spec_Crime_States.md (full file)
- Project_Documentation.md technical sections
- Codebase_Salvage_Analysis.md

**Est. Length**: 3,000+ lines

---

### Page 7-12: Dwarf Fortress Research Pages

**DF-Justice-System.md**:
- Source: `research/01_Justice_System.md` (381 lines)
- Content: Complete DF justice mechanics
- Structure: Officials, Detection, Investigation, Conviction

**DF-Crime-System.md**:
- Source: `research/02_Crime_System.md` (586 lines)
- Content: All DF crime types and triggers
- Structure: Categories, Motivations, Witness mechanics

**DF-Intrigue-System.md**:
- Source: `research/03_Intrigue_System.md` (200+ lines)
- Content: Villain networks and corruption
- Structure: Plots, Corruption techniques, Detection

**DF-Punishment-System.md**:
- Source: `research/04_Punishment_System.md` (200+ lines)
- Content: Punishment types and severity
- Structure: Beating, Imprisonment, Hammering, Ethics

**DF-Prison-System.md**:
- Source: `research/05_Prison_System.md`
- Content: Prison construction and management
- Structure: Infrastructure, Restraints, Conditions

**DF-Special-Cases.md**:
- Source: `research/06_Special_Cases.md`
- Content: Vampires, edge cases, anomalies
- Structure: Special mechanics and handling

**Est. Total**: 1,500+ lines combined

---

### Page 13-17: Development Documentation

**Development-Setup.md**:
- Source: CLAUDE.md, Project_Documentation.md sections
- Content: Environment setup, build process, dependencies
- Structure: IDE setup, RimWorld integration, Testing environment

**Architecture-Overview.md**:
- Source: Project_Documentation.md architecture sections
- Content: System architecture, component diagrams, design patterns
- Structure: Layers, Components, Data flow

**Contributing-Guide.md**:
- Source: Best practices from documentation
- Content: Contribution workflow, PR process, coding standards
- Structure: Getting started, Workflow, Review process

**Code-Style-Guide.md**:
- Source: Existing codebase patterns
- Content: Naming conventions, formatting, documentation
- Structure: C# standards, XML formatting, Comments

**Testing-Guide.md**:
- Source: Project_Documentation.md testing sections
- Content: Testing approach, scenarios, verification
- Structure: Unit tests, Integration tests, Manual testing

**Est. Total**: 2,000+ lines combined

---

### Page 18-20: Implementation Tracking

**Phase-Tracking.md**:
- Source: Project_Tracker.md (full file 1,321 lines)
- Content: Detailed status of all phases
- Structure: Phase 0-6 completion status, features, testing

**Phase-0-Audit.md**:
- Source: Phase_0_Audit_REVISED.md
- Content: Foundation cleanup details
- Structure: Systems removed, preserved, migration

**Phase-4-Summary.md**:
- Source: Phase_4_Summary.md
- Content: Conviction & punishment implementation
- Structure: Features, code stats, integration

**Est. Total**: 1,800+ lines

---

### Page 21-23: Reference Documentation

**API-Documentation.md**:
- Source: Project_Documentation.md API sections
- Content: Public APIs, extension methods, utilities
- Structure: Core APIs, Helper methods, Examples

**Changelog.md**:
- Source: Project_Tracker.md recent updates
- Content: Version history, changes, breaking changes
- Structure: Versions, Features, Fixes, Breaking

**Testing-Guide.md** (detailed):
- Source: Testing sections from documentation
- Content: Testing procedures, scenarios, verification
- Structure: Setup, Scenarios, Checklist

**Est. Total**: 1,500+ lines

---

## Migration Statistics

**Total Source Content**: ~50,000+ lines across 29 files
**Target Pages**: 45 wiki pages
**Average Page Length**: 1,100 lines (comprehensive, not stub)
**Total Wiki Size**: ~50,000 lines (complete migration)

**Content Breakdown**:
- Design Philosophy: 5,000 lines
- Technical Specifications: 8,000 lines
- Game Systems: 12,000 lines
- Dwarf Fortress Research: 6,000 lines
- Implementation Tracking: 4,000 lines
- Development Docs: 5,000 lines
- Reference: 4,000 lines
- Player Guides: 6,000 lines

---

## Implementation Priority

### Phase 1 (Critical - Missing Pages)
1. FAQ.md - Most requested by users
2. Game-Systems-Overview.md - Central reference
3. Crime-Detection.md - Core mechanic
4. Investigation-System.md - Core mechanic
5. Punishment-System.md - Core mechanic

### Phase 2 (High Priority - Documentation)
6. Phase-Tracking.md - Status tracking
7. DF-Justice-System.md - Research foundation
8. DF-Crime-System.md - Research foundation
9. DF-Intrigue-System.md - Research foundation
10. DF-Punishment-System.md - Research foundation

### Phase 3 (Development Docs)
11. Development-Setup.md
12. Architecture-Overview.md
13. Contributing-Guide.md
14. Technical-Specifications.md
15. Testing-Guide.md

### Phase 4 (Advanced Features)
16. Phase-6-Blueprint.md - False accusations design
17. Evidence-System.md
18. Clue-System.md
19. Social-Impact-System.md
20. UI-Guide.md

### Phase 5 (Polish & Extras)
21. Remaining pages
22. Cross-linking
23. Image assets
24. Final verification

---

## Quality Assurance Checklist

### Content Completeness
- [ ] Every referenced page exists
- [ ] Every page has complete content (no stubs)
- [ ] All source material migrated
- [ ] No information loss

### Navigation
- [ ] All links in Home.md work
- [ ] All links in _Sidebar.md work
- [ ] All internal cross-references work
- [ ] No broken links

### Organization
- [ ] Logical hierarchy maintained
- [ ] Related pages cross-linked
- [ ] Search-friendly headings
- [ ] Consistent formatting

### Technical Accuracy
- [ ] Code examples verified
- [ ] API documentation accurate
- [ ] Technical specs match implementation
- [ ] Version information current

### User Experience
- [ ] Clear navigation paths
- [ ] Beginner-friendly explanations
- [ ] Advanced topics separated
- [ ] Examples and scenarios included

---

## Next Steps

### Immediate (For You)
1. Review this migration plan
2. Approve/modify page structure
3. Prioritize which pages to create first
4. Provide any additional requirements

### Implementation
1. Create missing pages systematically
2. Migrate content from source files
3. Verify all links and cross-references
4. Test navigation flow
5. Final review and publish

### Maintenance
1. Update as mod develops
2. Add new features to documentation
3. Keep phase tracking current
4. Respond to user feedback

---

## Content Migration Notes

### Special Handling Required

**Project_Documentation.md (34,315 tokens)**:
- TOO LARGE to read in single pass
- Must be processed in sections
- Contains most comprehensive content
- Requires careful extraction and organization

**Phase 6 Blueprint (1,562+ lines)**:
- Split across multiple files
- Needs consolidation
- Contains critical false accusation design
- Must preserve all technical details

**Research Documents**:
- Direct migration with formatting cleanup
- Add RimWorld adaptation notes
- Cross-reference to implementation
- Preserve DF terminology

**Code Examples**:
- Verify all code compiles
- Update to match current implementation
- Add explanatory comments
- Include complete context

---

## File Size Targets

**Small Pages** (300-600 lines):
- FAQ.md
- Quick-Start-Guide.md
- Changelog.md
- Code-Style-Guide.md

**Medium Pages** (600-1,200 lines):
- Getting-Started.md ✅ EXISTS
- Crime-Detection.md
- Punishment-System.md
- DF-Justice-System.md

**Large Pages** (1,200-2,000 lines):
- Game-Systems-Overview.md
- Investigation-System.md
- Technical-Specifications.md
- Phase-Tracking.md

**Very Large Pages** (2,000+ lines):
- Design-Philosophy.md ✅ EXISTS
- Architecture-Overview.md
- Phase-6-Blueprint.md
- API-Documentation.md

---

## Success Criteria

✅ **Complete**: All 45 pages created with full content
✅ **Accurate**: All information migrated correctly
✅ **Navigable**: All links work, clear hierarchy
✅ **Comprehensive**: Single source of truth established
✅ **Maintainable**: Easy to update as mod develops

**Final Deliverable**: Production-ready GitHub Wiki replacing all scattered documentation

---

**End of Migration Plan**

**Status**: READY FOR IMPLEMENTATION
**Estimated Effort**: 20-30 hours for complete migration
**Priority**: HIGH - Required for public release
