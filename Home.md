# Law and Order - RimWorld Justice System Mod

Welcome to the comprehensive documentation for **Law and Order**, a Dwarf Fortress-inspired total conversion of RimWorld's justice system.

## Overview

Law and Order transforms RimWorld's simple justice mechanics into a complex, emergent narrative system featuring:

- **Imperfect Information**: Crimes require witnesses to be detected
- **Investigation Gameplay**: Interrogate suspects, gather evidence, discover truth
- **Hidden Identities**: Sanguophages and infiltrators conceal their nature
- **False Accusations**: Social dynamics create uncertainty and drama
- **Fog of War Integration**: Crime visibility based on colonist line-of-sight
- **Graduated Punishments**: Imprisonment, beatings, fines, execution, exile

## Quick Navigation

### For Players
- **[Getting Started](Getting-Started)** - Installation and first steps
- **[Game Systems Overview](Game-Systems-Overview)** - How the mod works
- **[FAQ](FAQ)** - Common questions and answers

### For Developers
- **[Development Setup](Development-Setup)** - Setting up your development environment
- **[Architecture Overview](Architecture-Overview)** - System design and structure
- **[Contributing Guide](Contributing-Guide)** - How to contribute to the mod

### Design Documentation
- **[Design Philosophy](Design-Philosophy)** - Core vision and principles
- **[Crime State System](Crime-State-System)** - Hidden/Suspected/Convicted mechanics
- **[Phase 6 Blueprint](Phase-6-Blueprint)** - False accusations and infiltration design

### Implementation
- **[Current Status](Current-Status)** - What's implemented and what's planned
- **[Implementation Roadmap](Implementation-Roadmap)** - Development phases
- **[Phase Tracking](Phase-Tracking)** - Detailed phase completion status

### Research & References
- **[Dwarf Fortress Research](Dwarf-Fortress-Research)** - Inspiration and mechanics analysis
- **[RimWorld Integration](RimWorld-Integration)** - How we integrate with RimWorld systems

## Current Status

**Latest Version**: Phase 5 Complete (November 2025)
**Current Branch**: phase-0-foundation
**RimWorld Version**: 1.6

### Implemented Systems
- Core Crime State System (Hidden/Suspected/Convicted)
- Fog of War witness detection
- Investigation and interrogation
- Conviction and punishment system
- Justice UI with case management
- Evidence and clue system
- Crime scene analysis

### In Development
- Phase 6: False accusations and social manipulation
- Hidden identity system for infiltrators
- Intelligence gathering mechanics
- Accomplice recruitment system

## Key Features

### 1. Three-State Crime Visibility

**Hidden** - Crime occurred but no witnesses
- Not visible in UI
- Can be discovered through interrogation or investigation
- Pawns can "get away with it"

**Suspected** - Crime witnessed or confessed
- Case opened in Justice tab
- Under investigation
- Player must decide guilt

**Convicted** - Formally found guilty
- Punishment assigned
- Permanent record
- Social consequences

### 2. Dwarf Fortress-Inspired Mechanics

Drawing directly from Dwarf Fortress design philosophy:
- **Imperfect justice system** creates emergent narratives
- **False accusations** based on grudges and lies
- **Infiltrator mechanics** where agents corrupt from within
- **Witness reliability** affected by relationships and conditions
- **Social cascades** from unjust convictions

### 3. Real Fog of War Integration

Crime detection depends on colonist vision:
- Line-of-sight checks determine witnesses
- Darkness and weather reduce detection
- Distance affects witness reliability
- Creates genuine mystery and uncertainty

## Documentation Structure

This wiki is organized into the following sections:

### Player Documentation
Documentation for players using the mod:
- Installation and setup
- Gameplay mechanics
- UI guides
- Tips and strategies

### Developer Documentation
For mod developers and contributors:
- Development environment setup
- Codebase structure
- API documentation
- Testing procedures

### Design Documentation
Design philosophy and technical specifications:
- Core design principles
- System architecture
- State machines and flows
- Balance considerations

### Research Documentation
Background research informing the mod:
- Dwarf Fortress mechanics analysis
- Crime systems in other games
- Justice system design patterns

## Community

- **GitHub Repository**: [Law-and-Order](https://github.com/YourUsername/Law-and-Order)
- **Issue Tracker**: [Report Bugs](https://github.com/YourUsername/Law-and-Order/issues)
- **Discussions**: [GitHub Discussions](https://github.com/YourUsername/Law-and-Order/discussions)

## License

This mod is licensed under [appropriate license]. See LICENSE file in the repository.

## Credits

- **Dwarf Fortress** by Bay 12 Games - Primary inspiration
- **Real Fog of War** mod - Essential dependency
- **RimWorld Modding Community** - Support and resources

---

**Last Updated**: November 16, 2025
**Wiki Version**: 1.0
