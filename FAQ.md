# Frequently Asked Questions (FAQ)

## General Questions

### What is Law and Order?

Law and Order is a comprehensive total conversion mod for RimWorld 1.6 that replaces the vanilla justice system with a Dwarf Fortress-inspired investigation and crime detection system. It features imperfect information, witness detection, interrogations, evidence gathering, and graduated punishments.

### Is this mod compatible with existing saves?

**NO**. Law and Order requires a **new game save**. The mod makes fundamental changes to how RimWorld tracks crimes, manages justice, and handles pawn behavior. Adding it to an existing save will cause issues including:
- Missing crime records for past incidents
- Broken case tracking
- Incorrect punishment states
- Save corruption risk

**Always start a fresh colony when enabling this mod.**

### What RimWorld version does this require?

**RimWorld 1.6** (build 1.6.4628 or later). The mod is built specifically for RimWorld 1.6 and will NOT work with 1.5 or earlier versions.

### What mods are required?

**Absolutely Required**:
- **Real Fog of War** - Crime detection depends on line-of-sight mechanics
- **HugsLib** (version 12.0.0+) - Framework for mod functionality
- **Harmony** - Usually auto-installed with HugsLib

**Optional but Recommended**:
- **Ideology DLC** - Enables additional features
- **Biotech DLC** - Better sanguophage integration (Phase 6+)

### Is Real Fog of War really required?

**YES, absolutely required.** The core crime detection system uses Real Fog of War's line-of-sight calculations to determine witnesses. Without it:
- ALL crimes would be instantly detected (breaks game design)
- OR no crimes would be detected (also breaks game)
- The mod will not function correctly

Install Real Fog of War before Law and Order.

### What makes this different from vanilla RimWorld justice?

**Vanilla RimWorld**:
- Crimes auto-detected (omniscient system)
- Simple mood debuffs
- Limited punishment options
- No investigation
- Always know who committed crime

**Law and Order**:
- Crimes require witnesses (imperfect information)
- Complex case management
- 5 punishment types (imprisonment, fine, beating, execution, exile)
- Interrogation and evidence gathering
- Hidden crimes that can go unsolved
- False accusations possible
- Investigation gameplay

See [Design Philosophy](Design-Philosophy) for detailed comparison.

### Can I disable false accusations?

**In Phase 6+, NO.** False accusations are a core feature of the system, not an optional add-on. The design philosophy is:

> "False accusations create drama, not frustration. They are what make the justice system meaningful and investigation important."

However, **before Phase 6**, false accusations don't exist yet, so this isn't an issue in current versions.

In Phase 6+, you won't be able to disable false accusations, but you will have tools to:
- Investigate thoroughly before convicting
- Discover truth through interrogation
- Exonerate the falsely accused
- Punish false witnesses

See [Phase-6-Blueprint](Phase-6-Blueprint) for details.

---

## Gameplay Questions

### Why can't I see some crimes in the UI?

**This is intentional!** Crimes exist in three visibility states:

1. **Hidden** - No witnesses, not shown in UI
2. **Suspected** - Witnessed or confessed, shown in Justice tab
3. **Convicted** - Found guilty, punishment assigned

If a crime occurs with no colonist witnesses (everyone asleep, crime in darkness, out of line-of-sight), it stays **Hidden** until discovered through:
- Interrogation (confession)
- Investigation (evidence)
- Accidental discovery

This is a core feature, not a bug. See [Crime State System](Crime-State-System).

### How do I know if hidden crimes occurred?

You generally **don't know** unless you investigate. Signs that might indicate hidden crimes:
- Missing items (theft)
- Unexplained injuries (assault)
- Dead colonists with no known attacker (murder)
- Suspicious pawn behavior

To investigate:
1. Open Justice tab (J key)
2. Click "Investigate" button
3. Assign investigator
4. Interrogate suspects
5. Hope for confessions

### What if I convict the wrong person?

**This can happen**, especially with:
- Low evidence strength (<50%)
- Single unreliable witness
- False accusations (Phase 6+)
- Vampire frame-ups (Phase 6+)

**Consequences**:
- Innocent pawn punished
- Colony morale hit
- Social relationship damage
- Real criminal still free

**Prevention**:
- Only convict with strong evidence (>80%)
- Interrogate thoroughly before conviction
- Check witness reliability
- Look for conflicting evidence

**Mitigation**:
- Truth may be discovered later (Phase 6+)
- You can pardon/release if you realize mistake
- Social recovery takes time

This is an intentional feature creating meaningful choices and emergent narratives.

### How do I avoid tantrum spirals?

**Tantrum spirals** occur when harsh punishments stress colonists, causing more mental breaks, which require more punishment, creating a death spiral.

**Prevention Strategies**:

**1. Proportional Punishment**
- Don't execute for minor crimes
- Use fines for first offenses
- Reserve harsh punishment for serious crimes

**2. Consider Mental State**
- Mental break crimes (tantrum vandalism) deserve leniency
- Stressed colonists need help, not punishment
- Dismiss charges if pawn was clearly not in control

**3. Monitor Colony Mood**
- Check Needs tab regularly
- If average mood is low, delay punishments
- Focus on mood improvement before justice

**4. Limit Witnesses to Punishment**
- Fewer colonists witnessing execution = less stress
- Private punishment reduces cascade effect

**5. Improve Base Mood**
- Better food, recreation, rooms
- Reduce other stressors first
- Build mood buffer before harsh punishment

**6. Use Pardon System**
- Reduce sentences if spiral starts
- Release prisoners early
- Exile instead of execute

### How does evidence strength work?

Evidence strength is a 0-100% value indicating how confident the justice system is in the accusation.

**Factors**:
- **Witness Count**: More witnesses = higher evidence
  - 1 witness: Base 60%
  - 2 witnesses: 75% (corroboration bonus)
  - 3+ witnesses: 85%+

- **"Caught Red-Handed"**: +20% if witness within 5 tiles

- **Darkness Penalty**: ×0.6 if crime occurred in darkness

- **Confession**: 90% evidence (very strong)

- **Physical Evidence** (Phase 6+): +10-30% per clue found

**Interpretation**:
- 90-100%: Very confident, safe to convict
- 70-89%: High confidence, likely accurate
- 50-69%: Moderate confidence, investigate more
- Below 50%: Weak case, high false accusation risk

### What happens if I dismiss a case?

**Dismissing** drops all charges against the accused:
- Case closed permanently
- No punishment
- Pawn returns to normal duties
- No criminal record

**Effects**:
- Victim may be unhappy (no justice delivered)
- Accused relieved (avoided punishment)
- Real criminal still free if false accusation

**When to Dismiss**:
- Evidence is weak (<50%)
- Crime was minor (tantrum vandalism)
- Pawn too valuable to punish
- Strong suspicion of false accusation
- Crime occurred during mental break

### Can pawns get away with crimes?

**YES, absolutely!** This is a core feature.

**Scenario**: Colonist steals silver at night while everyone sleeps.
- Crime recorded internally as **Hidden**
- No witnesses saw it
- No case appears in UI
- Thief continues normal duties
- May never be discovered

**Discovery Methods**:
- Interrogation yields confession
- Observant colonist notices missing items
- Investigation uncovers evidence
- Another crime leads to this one

**Or**: Thief dies/leaves colony with secret intact. **They got away with it.**

This creates emergent narratives and makes investigation meaningful.

### How do I investigate crimes?

**Investigation System** (Phase 5+):

**Step 1: Open Justice Tab** (J key)
- Look for "Investigate" button (appears when investigation needed)

**Step 2: Assign Investigator**
- Select colonist with high Social skill
- Warden is ideal (trained in interrogation)

**Step 3: Interrogation**
- Investigator brings suspects to interrogation room
- Social skill check vs suspect's social skill
- Success = confession or information revealed

**Step 4: Review Results**
- New crimes may appear (confessions)
- Evidence strength increases
- Cases may be solved

**Tips**:
- High Social skill investigator (8+)
- Good interrogation room (table, chairs, clean)
- Suspect in good mood = more likely to cooperate
- Multiple interrogations may be needed

See [Investigation System](Investigation-System) for details.

### What's the best punishment for each crime type?

**General Guidelines**:

**Minor Crimes** (vandalism, disorderly conduct):
- **Fine**: 100-300 silver
- **Short Imprisonment**: 1-3 days
- Or **Dismiss** if mental break

**Moderate Crimes** (theft, assault):
- **Imprisonment**: 5-10 days
- **Fine**: 500-1000 silver
- **Beating**: Only if other options unavailable

**Serious Crimes** (major theft, serious assault):
- **Imprisonment**: 10-20 days
- **Execution**: If raider/hostile
- **Exile**: If colonist you want gone

**Capital Crimes** (murder, treason, mass destruction):
- **Execution**: Typical for murder
- **Life Imprisonment**: Permanent if you oppose execution
- **Exile**: Alternative to execution

**Factors to Consider**:
- Pawn's value to colony
- Colony mood state
- Victim's satisfaction desire
- Ideology beliefs (some ideologies prohibit execution)
- Risk of escape/repeat offense

---

## Technical Questions

### What's the performance impact?

**Minimal for most colonies.** Performance depends on:

**Colony Size**:
- 1-10 colonists: Negligible impact
- 10-20 colonists: <1% FPS impact
- 20+ colonists: 1-3% FPS impact
- Extremely large (50+): May see 5-10% impact

**Active Cases**:
- Each open case requires tracking
- Maximum recommended: 20 active cases
- Archive old cases to reduce overhead

**Real Fog of War**:
- FoW has its own performance cost
- Combined with Law & Order, expect ~5% total FPS impact
- Acceptable for most systems

**Optimizations**:
- Caching systems reduce tick load
- Lazy evaluation for UI updates
- Minimal save file overhead

### Is this compatible with [other mod]?

**Generally Compatible**:
- Most content mods (weapons, furniture, etc.)
- Faction mods (will apply to all factions)
- Quality of life mods
- Visual/UI mods

**Likely Incompatible**:
- Other justice overhaul mods
- Mods that modify arrest/imprisonment systems
- Mods that change pawn guilt tracking

**Special Cases**:
- **Combat Extended**: Unknown, needs testing
- **Psychology**: Should work, may have minor conflicts
- **Hospitality**: Works, applies to guests
- **Prison Labor**: May conflict with imprisonment system

If you find incompatibilities, report them on GitHub Issues.

### How do I report bugs?

**Preferred Method**: GitHub Issues

**Include**:
1. **Save File**: Upload your save (compress as .zip)
2. **Mod List**: Full list of active mods
3. **Error Logs**: From RimWorld/Player.log
4. **Steps to Reproduce**: Exactly how to trigger bug
5. **Expected vs Actual**: What should happen vs what does happen
6. **Screenshots**: If UI bug

**Access Logs**:
1. Press **~** (tilde) to open dev console
2. Click "Error" to see errors
3. Copy error text
4. OR navigate to `%appdata%\..\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Player.log`

**GitHub Issues**: [https://github.com/YourUsername/Law-and-Order/issues](https://github.com/YourUsername/Law-and-Order/issues)

### Can I contribute to development?

**YES!** Contributions welcome.

**Ways to Contribute**:
- **Code**: Implement features, fix bugs
- **Documentation**: Improve wiki, add examples
- **Testing**: Test new features, find bugs
- **Feedback**: Suggest improvements, balance tweaks
- **Art**: Create textures, icons, UI elements

**Getting Started**:
1. Read [Contributing Guide](Contributing-Guide)
2. Set up [Development Environment](Development-Setup)
3. Review [Code Style Guide](Code-Style-Guide)
4. Pick an issue from GitHub
5. Submit pull request

See [Contributing Guide](Contributing-Guide) for detailed workflow.

### Where can I get help?

**Resources**:
- **This FAQ**: You're reading it!
- **Wiki**: [Full documentation](Home)
- **GitHub Discussions**: Ask questions, discuss features
- **GitHub Issues**: Report bugs, request features
- **Discord** (if available): Real-time community help

**Best Practices**:
- Read existing documentation first
- Search GitHub Issues for similar problems
- Provide details when asking questions
- Be patient - this is a community project

---

## Design Questions

### Why does this mod work this way?

**Design Philosophy**: Law and Order is inspired by Dwarf Fortress's approach to justice:

**Imperfect Information**:
- Creates mystery and uncertainty
- Makes investigation meaningful
- Enables emergent narratives
- Prevents omniscient player knowledge

**False Accusations**:
- Create moral dilemmas
- Test player judgment
- Generate compelling stories
- Reflect real-world justice imperfection

**Social Consequences**:
- Punishments affect colony dynamics
- Relationships matter
- Unjust convictions have real costs
- Creates feedback loops

See [Design Philosophy](Design-Philosophy) for comprehensive explanation.

### Will there be a "casual mode" with less complexity?

**NO.** The mod's design intentionally embraces complexity:

From the design philosophy:
> "This mod is designed to create mystery, drama, and emergent narratives. If you want a simple, fair, predictable justice system, you want vanilla RimWorld, not this mod."

**However**, future updates may include:
- Better UI to reduce cognitive load
- Tutorials and tooltips
- Recommended settings for different playstyles
- Automation options for less micromanagement

But the core systems (imperfect information, false accusations, investigation) will remain.

### Why can't I see hidden crimes even in dev mode?

You **can** see hidden crimes in dev mode!

**Enable Hidden Crime Visibility**:
1. Enable God Mode (click crown icon in top menu)
2. Open Justice tab (J)
3. Go to Settings tab
4. Toggle "Show Hidden Crimes" to ON
5. Hidden crimes now visible with special indicator

**Warning**: This spoils the mystery and reduces gameplay value. Only use for debugging or if you're genuinely stuck.

### When will Phase 6 (false accusations) be released?

**Status**: Phase 6 is in design/early implementation.

**Timeline**: No firm release date. Development follows these priorities:
1. Foundation stability (Phase 0-5)
2. Bug fixes and balance
3. New feature implementation
4. Testing and polish

Check [Current Status](Current-Status) and [Implementation Roadmap](Implementation-Roadmap) for updates.

**Want to Help?**: Contribute to development! See [Contributing Guide](Contributing-Guide).

---

## Troubleshooting

### "Justice tab won't open" / "J key doesn't work"

**Possible Causes**:
1. Mod not loaded
2. Keybind conflict
3. Mod load order wrong

**Solutions**:
1. **Verify Mod Loaded**:
   - Open Mod Settings
   - Confirm "Law and Order" is checked and active
   - Check for red error text

2. **Check Keybind**:
   - Open Options ’ Controls
   - Search for "Justice"
   - Verify keybind (should be J)
   - Rebind if conflict

3. **Check Load Order**:
   - Harmony
   - HugsLib
   - Real Fog of War
   - Law and Order
   - Restart RimWorld after changing

4. **Check Errors**:
   - Press **~** (tilde key)
   - Look for red errors mentioning Law and Order
   - Report on GitHub if found

### "Crimes not being detected"

**Check**:
1. **Is Real Fog of War active?**
   - Must be installed and enabled
   - Check colonist vision radius is visible

2. **Were there witnesses?**
   - Colonists must have line-of-sight
   - Check if anyone was awake/nearby
   - Darkness reduces detection

3. **Is the crime actually hidden?**
   - This may be intentional!
   - No witnesses = Hidden crime
   - Try interrogation to discover

**Solutions**:
- Ensure Real FoW is installed and working
- Position colonists for better coverage
- Improve lighting in high-crime areas
- Accept that some crimes stay hidden (feature, not bug)

### "Interrogation not working"

**Symptoms**:
- Clicking "Investigate" does nothing
- No interrogations happen
- No confessions ever obtained

**Check**:
1. **Do you have a warden assigned?**
   - At least one colonist with Warden work enabled
   - High social skill recommended

2. **Is there a prison/interrogation room?**
   - Need a table and chair
   - Room must be accessible
   - Suspect must be able to reach it

3. **Is the suspect available?**
   - Not downed/incapacitated
   - Not in another job
   - Not fleeing map

**Solutions**:
- Assign warden (Work tab ’ Warden priority 1)
- Build interrogation room (table + 2 chairs)
- Ensure suspect is available
- Try manual arrest if automated doesn't work

### "Punishment not executing"

**By Punishment Type**:

**Imprisonment**:
- L No prison beds ’ Build prisoner beds
- L No wardens assigned ’ Enable Warden work
- L Pawn not arrested ’ Manually arrest if needed

**Fine**:
- L Pawn has no silver ’ Fine will fail, use other punishment
- L Silver in inaccessible stockpile ’ Check zone access

**Beating**:
- L No colonist with violence enabled ’ Enable violence for at least one colonist
- L Pawn fled map ’ Punishment canceled

**Execution**:
- L No execution spot ’ Build execution spot (Misc menu)
- L No colonist willing to execute ’ Enable violence, check mood

**Exile**:
- L Pawn unable to leave map ’ Check for blockers (doors, walls)
- L Pawn downed ’ Wait for recovery

**General Solution**: Build required infrastructure and assign appropriate colonists to work types.

### "Save file corruption" / "Game won't load"

**If you added Law and Order to existing save**:
- **This is expected.** The mod requires a new game.
- Removing the mod may fix loading, but your justice data is lost.
- **Solution**: Start a new colony with the mod enabled from the beginning.

**If save worked before, now broken**:
1. **Check for mod updates**: Law and Order or dependencies may have updated
2. **Disable other mods**: Isolate if conflict is causing issue
3. **Check error logs**: Look for specific error messages
4. **Report bug**: If Law and Order is causing corruption, report on GitHub with save file

**Prevention**:
- Regular backups (RimWorld auto-saves, but manually backup important colonies)
- Test mod changes on test saves first
- Keep mods updated

### "False accusations happening too often" (Phase 6+)

**This is intentional!** False accusations are a core feature designed to create drama.

**Target Rate**: ~10-15% of accusations are false.

**If it feels excessive**:
- You may be noticing false accusations more because they're dramatic
- Cognitive bias: False accusation stands out more than 9 correct accusations
- Investigation will reveal truth eventually

**Mitigation**:
- Investigate thoroughly before convicting
- Only convict with high evidence (>80%)
- Use interrogation to verify witness testimony
- Accept that mistakes will happen (part of the experience)

**Cannot be disabled** - this is a design decision, not a setting.

### "Too many open cases"

**Causes**:
- High crime rate
- Not convicting/dismissing regularly
- Multiple raids creating many assault cases

**Solutions**:

**1. Regular Case Management**:
- Review Justice tab daily
- Batch-process similar cases
- Convict or dismiss promptly

**2. Batch Conviction**:
- Select multiple similar cases
- Click "Convict Selected"
- Apply same punishment to all

**3. Mass Dismiss**:
- For minor raider assaults, dismiss en masse
- Focus on serious crimes only
- Use filters (coming in future update)

**4. Reduce Crime Rate**:
- Improve colony mood (less tantrums)
- Better security (fewer raider breaches)
- Assign guards (prevent internal crimes)

**5. Archive Old Cases**:
- Future feature: Auto-archive cases >60 days old
- Reduces UI clutter

---

## Advanced Topics

### How does interrogation success probability work?

**Formula** (simplified):
```
Success Chance = Base 30%
  + (Interrogator Social Skill × 3%)
  - (Suspect Social Skill × 2%)
  + Relationship Bonus (-20% to +20%)
  + Mood Modifier (-15% to +15%)
```

**Example**:
- Interrogator: Social 10 = +30%
- Suspect: Social 5 = -10%
- Friends (+10 opinion) = +5%
- Suspect happy mood = -10%
- **Total: 45% chance** of confession

**Max Success**: ~85% (legendary social interrogator vs low-social, unhappy suspect)
**Min Success**: ~5% (no social skill vs master liar)

### What happens to crimes when a pawn dies?

**Suspected Cases**:
- Remain open but marked as "deceased"
- Can still be convicted (posthumous justice)
- OR dismissed as moot

**Convicted Cases**:
- Punishment canceled if pending
- Record remains for history

**Hidden Crimes**:
- Stay hidden forever
- Pawn "got away with it"
- Unless confession extracted before death

### Can I manually create cases?

**Not currently.** Cases are created automatically when:
- Crime is witnessed
- Confession obtained through interrogation
- Evidence discovered

**Dev Mode Workaround**:
- Enable dev mode
- Use "Create Crime" debug action (if available)
- Manually set crime state

**Future Feature**: Player-initiated investigations may allow creating cases from suspicion.

### How do ideologies interact with justice?

**Ideology Integration** (if DLC enabled):

**Precepts Affecting Punishment**:
- Execution preference (required, acceptable, abhorrent)
- Violence beliefs (pacifist vs militant)
- Punishment severity expectations

**Cultural Variation**:
- Some ideologies demand harsh punishment
- Others prohibit certain punishment types
- Creates tension between justice and ideology

**Social Impact**:
- Punishing based on ideology reduces mood impact
- Going against ideology creates dissatisfaction

**Future**: More ideology integration planned (trials, justice rituals).

### What's the relationship between witness distance and reliability?

**Witness Reliability by Distance**:
- **0-5 tiles**: "Caught red-handed" (+20% evidence)
- **6-15 tiles**: Full reliability (100%)
- **16-25 tiles**: Reduced reliability (75%)
- **26+ tiles**: Low reliability (50%)

**Modifiers**:
- **Darkness**: ×0.6 evidence strength
- **Weather (rain/fog)**: ×0.8 evidence strength
- **Obstacles**: May block line-of-sight entirely

**Example**:
- Witness at 8 tiles, daylight = 100% reliable
- Witness at 20 tiles, darkness = 75% × 0.6 = 45% reliable

### Can I pardon convicted pawns?

**Yes!** Pardon system available:

**Method**:
1. Open Justice tab
2. Go to Convictions tab
3. Select convicted pawn
4. Click "Pardon" button
5. Confirm

**Effects**:
- Punishment canceled immediately
- Released from prison
- Criminal record remains but marked "Pardoned"
- Victim may be unhappy
- Pawn relieved

**Use Cases**:
- Realized false conviction
- Punishment too harsh
- Need pawn urgently
- Tantrum spiral prevention

---

## Future Features

### What's planned for future updates?

See [Implementation Roadmap](Implementation-Roadmap) for details.

**Phase 6** (In Development):
- False accusations based on grudges
- Hidden identity system (infiltrators, sanguophages)
- Intelligence gathering and espionage
- Evidence planting and frame-ups
- Witness reliability system

**Phase 7+** (Planned):
- Court trials with jury system
- Legal representation (defense attorneys)
- Plea bargaining
- Statute of limitations
- Forensic investigation

**Quality of Life**:
- Improved UI and filtering
- Batch operations for cases
- Auto-dismiss minor crimes option
- Customizable punishment severity
- Better tutorial and onboarding

### Will there be Steam Workshop version?

**Yes**, Steam Workshop release planned after:
1. Phase 6 completion
2. Thorough beta testing
3. Documentation finalization
4. Balance verification

**Current**: GitHub releases only (manual installation)

**Future**: Steam Workshop for easy installation

---

**Last Updated**: November 16, 2025
**Wiki Version**: 1.0
**Mod Version**: Phase 5 (latest)

**Still have questions?** Ask in [GitHub Discussions](https://github.com/YourUsername/Law-and-Order/discussions)!
