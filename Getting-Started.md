# Getting Started

## Overview

This guide will help you install and start using the Law and Order mod for RimWorld 1.6.

**Important**: Law and Order significantly changes how you play RimWorld. Read the [Design Philosophy](Design-Philosophy) to understand if this mod is right for you.

## Prerequisites

### Required

**RimWorld Version**: 1.6 (1.6.4628 or later)

**Required Mods**:
- [HugsLib](https://steamcommunity.com/sharedfiles/filedetails/?id=818773962) - Framework for mod functionality
- [Real Fog of War](https://steamcommunity.com/sharedfiles/filedetails/?id=1619712464) - **ESSENTIAL** - Crime detection depends on colonist vision

### Optional but Recommended

- [Harmony](https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077) - Usually auto-installed with HugsLib
- Development Mode enabled for debugging

## Installation

### Steam Workshop (Recommended)

1. Subscribe to [Law and Order](https://steamcommunity.com/workshop/filedetails/?id=XXXXX) on Steam Workshop
2. Subscribe to all required dependencies (HugsLib, Real Fog of War)
3. Launch RimWorld
4. Enable the mod in Mod Settings
5. **Load Order** (very important):
   ```
   Core
   HugsLib
   Real Fog of War
   Law and Order
   [Other mods]
   ```

### Manual Installation

1. Download latest release from [GitHub Releases](https://github.com/YourUsername/Law-and-Order/releases)
2. Extract to RimWorld's `Mods` folder:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\RimWorld\Mods\Law and Order
   ```
3. Install required dependencies manually
4. Enable mod in Mod Settings with correct load order

## First Game Setup

### Start a New Game

**Important**: Law and Order requires a fresh game save. It will NOT work properly when added to existing saves.

**Recommended Setup**:
- Start with Randy Random or Cassandra on normal difficulty
- Choose a starting scenario with 3-5 colonists
- Ensure diverse social skills among colonists (one high-social warden)
- Consider enabling Ideology DLC for additional features

### Initial Settings

1. Press **J** to open the Justice tab
2. Navigate to **Settings** tab
3. Configure options:
   - **Show Hidden Crimes**: Keep OFF (god mode only, spoils mystery)
   - **Auto-Convict Red-Handed**: ON for convenience, OFF for full control
   - **Enable False Accusations**: Keep OFF initially (Phase 6 feature)
   - **Statute of Limitations**: 60 days recommended

## Understanding the Basics

### The Three Crime States

Every crime exists in one of three states:

**Hidden** - No witnesses, not visible in UI
- Crime occurred but no one saw it
- Can be discovered through interrogation
- Pawn may get away with it

**Suspected** - Witnessed or confessed
- Shows in Justice tab
- Evidence strength determines confidence
- Awaiting your judgment

**Convicted** - Formally found guilty
- Punishment assigned
- Permanent record
- Social consequences

See [Crime State System](Crime-State-System) for details.

### How Crimes Are Detected

**Witness Detection**:
1. Crime occurs (raider attacks, colonist tantrum, etc.)
2. Real Fog of War checks which colonists can see the location
3. If witnesses found → Crime becomes **Suspected** and case opens
4. If no witnesses → Crime stays **Hidden**

**Factors Affecting Detection**:
- **Distance**: Colonists must be within sight range
- **Lighting**: Darkness reduces detection (×0.5 multiplier)
- **Weather**: Rain/fog reduces visibility
- **Line-of-Sight**: Walls and obstacles block vision
- **Consciousness**: Sleeping/unconscious colonists don't witness

### Using the Justice Tab

Press **J** to open the Justice window.

**Three Tabs**:

1. **Open Cases** - Active investigations
   - Lists all Suspected cases
   - Shows evidence strength, witnesses, days ago
   - Actions: Convict, Dismiss, Investigate

2. **Convictions** - Historical record
   - All convicted pawns
   - Punishment status (pending/in-progress/complete)
   - Crime details and dates

3. **Settings** - Mod configuration
   - Only available in god mode
   - Adjust auto-conviction and visibility settings

### Your First Crime

When a raider attacks:

1. **Crime Detected**: If colonists witness the attack, crime becomes Suspected
2. **Case Opens**: New entry appears in Justice tab → Open Cases
3. **Review Evidence**: Check witness count and evidence strength
4. **Make Decision**:
   - **Convict**: Select crimes, click "Convict Selected", choose punishment
   - **Dismiss**: Drop charges if evidence insufficient
   - **Investigate**: Interrogate for confessions (if prisoner)

## Common Scenarios

### Scenario 1: Raider Attacks

```
Raider shoots Bob in daylight, 3 colonists nearby
→ Crime: Assault detected as Suspected (90% evidence)
→ Case opens in Justice tab
→ Capture raider
→ Interrogate (optional, may reveal other hidden crimes)
→ Convict and choose punishment (imprisonment or execution)
```

### Scenario 2: Colonist Mental Break

```
Alice has tantrum, destroys furniture at night
→ No colonists nearby (everyone asleep)
→ Crime: Vandalism recorded as Hidden
→ Nothing shows in UI
→ Later, interrogate Alice
→ Alice confesses, crime becomes Suspected
→ Decide to dismiss (mental break) or convict
```

### Scenario 3: Theft Accusation

```
Silver missing from stockpile
→ Bob was seen nearby (1 witness, medium distance)
→ Crime: Theft suspected (65% evidence)
→ Case opens against Bob
→ Investigate: Interrogate Bob
→ Bob confesses to multiple thefts
→ Convict with fine or imprisonment
```

## Managing Justice

### Best Practices

**Assign a Warden**:
- High social skill (8+)
- Enable Warden work type
- Build interrogation room with table and chairs

**Build Proper Facilities**:
- Prison with beds for captured raiders
- Interrogation room (table, chairs, good mood/cleanliness)
- Punishment facilities if needed

**Regular Reviews**:
- Check Justice tab daily
- Don't let cases pile up
- Balance justice with colony morale

**Evidence Threshold**:
- >80% evidence = Very confident, safe to convict
- 50-80% evidence = Moderate confidence, investigate more
- <50% evidence = Weak case, may be false accusation

### Avoiding Tantrum Spirals

**Warning Signs**:
- Multiple colonists at low mood
- Harsh punishments causing colony-wide debuffs
- Friends of convicted becoming angry

**Prevention**:
- Use proportional punishments (beatings for minor crimes, not execution)
- Consider dismissing charges for mental break crimes
- Monitor mood effects in Needs tab
- Pardon or reduce punishment if spiral starts

## Troubleshooting

### "Crimes not being detected"

**Check**:
- Is Real Fog of War installed and enabled?
- Are colonists awake and nearby when crimes occur?
- Is there line-of-sight (no walls blocking view)?
- Is lighting sufficient (crimes in darkness often Hidden)?

**Solution**: Ensure FoW is working, check colonist positions during incidents

### "Too many Hidden crimes"

**This is intentional!** Hidden crimes are a core feature. Crimes without witnesses stay hidden unless:
- Discovered through interrogation
- Revealed by investigation
- Confessed voluntarily

**Not a bug**: Pawns can get away with crimes, creating emergent narratives

### "Innocent pawn convicted"

**This is a feature!** False accusations are intended:
- Witness may have lied (grudge)
- Wrong person identified in chaos
- Vampire or infiltrator framed them

**Solutions**:
- Thoroughly investigate before convicting
- Check witness reliability
- Look for conflicting evidence
- Use interrogation to verify

### "Punishment too harsh / too lenient"

**Customization coming**: Phase 6+ will add more punishment customization

**Current workarounds**:
- Manually manage punishment durations
- Use pardon system for overly harsh sentences
- Mod settings may add sliders in future updates

## Next Steps

**Learn More**:
- [Game Systems Overview](Game-Systems-Overview) - Detailed mechanics
- [UI Guide](UI-Guide) - Complete UI reference
- [FAQ](FAQ) - Common questions

**Advanced Topics**:
- [Investigation System](Investigation-System) - Interrogation and evidence gathering
- [Punishment System](Punishment-System) - Punishment types and effects
- [Crime Detection](Crime-Detection) - How witness detection works

**Design Background**:
- [Design Philosophy](Design-Philosophy) - Why the mod works this way
- [Dwarf Fortress Research](Dwarf-Fortress-Research) - Inspiration and mechanics

## Getting Help

**Found a Bug?**
- Report at [GitHub Issues](https://github.com/YourUsername/Law-and-Order/issues)
- Include: save file, mod list, error logs

**Have Questions?**
- Check [FAQ](FAQ) first
- Ask in [GitHub Discussions](https://github.com/YourUsername/Law-and-Order/discussions)
- Discord community (link TBD)

**Want to Contribute?**
- See [Contributing Guide](Contributing-Guide)
- Review [Development Setup](Development-Setup)

---

**Welcome to Law and Order!** Prepare for investigation, uncertainty, and emergent justice narratives!
