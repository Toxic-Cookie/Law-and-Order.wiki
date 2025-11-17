# Prison System

## Overview

The prison system manages the physical confinement of criminals before trial and during punishment. While Law and Order uses RimWorld's built-in prisoner mechanics, this guide covers integration with the mod's justice system and Dwarf Fortress-inspired prison design principles.

**Scope**: Pre-trial detention, slave barracks, prison quality impacts

## Related Pages
- [Punishment-System](Punishment-System.md) - What happens after conviction
- [Trial System](Trial-System.md) - Court proceedings
- [Social System](Social-System.md) - Mood impacts of prison conditions

---

## Prison Roles in Justice Flow

### Pre-Trial Detention

**Purpose**: Hold accused criminals before court hearing

**Duration**: From arrest until hearing completion (variable)

**Mechanics**:
- Standard RimWorld prisoner system
- Cannot work or participate in colony
- Must be fed and managed
- Requires prison cell/barracks

### Post-Trial: Enslavement

**Purpose**: Convicted debtors working off sentences

**Duration**: Until debt fully paid (days to weeks)

**Mechanics**:
- Converted from prisoner to slave after hearing
- Can work and reduce debt daily
- Requires slave barracks (can be same as prison)
- Subject to suppression and mood management

---

## Prison Infrastructure

### Minimum Requirements

**Pre-Trial Prison**:
- Room with sleeping spot or bed
- Door (ideally locked from outside)
- Designated as prison in RimWorld
- Food and water access

**Slave Barracks** (Post-Conviction):
- Same as prison, but designated for slaves
- Work areas accessible
- Suppression management tools (future: whipping posts)

### Recommended Layout

**Small Colony (1-3 prisoners)**:
```
┌───────────────┐
│  [Bed] [Bed]  │  Individual or shared cells
│  [Food]       │  Food stockpile nearby
│     [Door]    │  Locked door
└───────────────┘
```

**Medium Colony (4-10 prisoners/slaves)**:
```
┌─────────────────────────────────┐
│ [Bed] [Bed] [Bed] [Bed] [Bed]  │  Barracks style
│ [Bed] [Bed] [Bed] [Bed] [Bed]  │  More efficient
│                                  │
│ [Table] [Chairs]                │  Rec area
│ [Food Stockpile]                │
│                                  │
│              [Door]              │
└─────────────────────────────────┘
```

**Large Colony (10+ prisoners/slaves)**:
```
Multiple prison wings:
- Low security: Minor offenders, barracks
- Medium security: Standard criminals, cells
- High security: Dangerous criminals, isolated cells
```

---

## Prison Quality Impact

### DF Inspiration: Luxury Prisons

**From DF Prison_System.md research**:

DF players create "luxury prisons" to minimize prisoner stress:
- Legendary engraved walls
- High-quality furniture
- Adjacent food/drink stockpiles
- Wells for water
- Temples within reach
- Masterwork restraints (platinum chains)

**Result**: Imprisonment becomes almost pleasant, minimal psychological damage

### RimWorld Adaptation

**Room Quality Factors**:
- Room impressiveness (walls, floor, furniture)
- Bed quality (poor/normal/good/excellent)
- Recreation items (chess, TV, etc.)
- Food quality (simple meals vs lavish)
- Temperature control
- Cleanliness

**Mood Impact**:
| Prison Quality | Mood Modifier | Rebellion Risk | Notes |
|----------------|---------------|----------------|-------|
| Awful | -15 | Very High | Dirty, cramped, poor furniture |
| Poor | -10 | High | Basic amenities only |
| Acceptable | -5 | Moderate | Standard prison |
| Good | 0 | Low | Comfortable conditions |
| Excellent | +5 | Very Low | Luxury accommodations |

**Strategic Consideration**:
- **Harsh Prisons**: Low cost, high rebellion risk, faster mental breaks
- **Luxury Prisons**: High cost, low rebellion risk, easier management

---

## Dwarf Fortress Prison Mechanics

### Restraint Types (DF)

**From DF_Prison_System.md**:

**Chains** (recommended):
- Prisoner can move in 3×3 area
- Can access food/drink independently
- Can use furniture within reach
- Lower maintenance

**Ropes** (not recommended):
- Same mobility as chains
- Can break during tantrums
- Less secure

**Cages** (high security):
- Complete enclosure, no movement
- Must be manually fed
- High maintenance
- Maximum security

### RimWorld Prison Design

**RimWorld doesn't have chains/cages** - uses room-based containment:
- Prisoners stay in designated prison rooms
- Doors keep them contained
- No physical restraints (unless modded)

**Adaptation**:
- **Low Security**: Unlocked doors, barracks-style, trust system
- **Medium Security**: Locked doors, individual cells
- **High Security**: Isolated cells, reinforced walls, constant guard presence

---

## Feeding and Care

### Automatic Feeding

RimWorld wardens automatically deliver food to prisoners:
- Meals brought from food stockpile
- Delivered to prisoner's cell
- Frequency depends on hunger level

**Optimization**:
- Place food stockpile adjacent to prison
- Assign dedicated warden for faster delivery
- Use nutrient paste dispenser for efficiency (mood penalty)

### Medical Care

**Pre-Trial Prisoners**:
- Standard prisoner medical care settings
- Treated by doctors as per colony medical policy
- Important: Keep alive for trial!

**Post-Trial Slaves**:
- Slave medical care settings
- May receive lower priority than colonists
- Balance: Keep productive vs cost of treatment

---

## Slave Barracks (Post-Conviction)

### Transition from Prison

After court hearing:
```
Prisoner convicted → Enslaved → Moved to slave barracks (or remains in same cell)
```

**Mechanical Difference**:
- **Prisoners**: Cannot work, pure cost
- **Slaves**: Can work, productive, reduce debt daily

### Slave Barracks Design

**Minimal** (cheapest):
- Sleeping spots on floor
- Basic food/water
- No recreation
- **Result**: High rebellion risk, slow work (-mood)

**Standard** (recommended):
- Beds
- Basic furniture (table, chairs)
- Some recreation (chess board)
- Acceptable food
- **Result**: Manageable, steady work

**Comfortable** (expensive but effective):
- Quality beds
- Good furniture
- Multiple recreation options
- Good food
- Temperature control
- **Result**: Low rebellion, faster work (+mood, +suppression)

---

## Security Considerations

### Escape Prevention

**RimWorld Prisoners**:
- Doors (locked)
- Walls (solid, not easily destroyed)
- Guard posts (optional, future feature)
- Distance from colony edge (harder to flee)

**Suppression Management** (for slaves):
- Higher suppression → less likely to rebel/escape
- Court hearings provide suppression bonuses
- Warden interactions increase suppression
- Poor conditions decrease suppression

### Rebellion Response

**If prisoner/slave escapes or rebels**:
1. Wardens attempt to re-capture
2. Use of non-lethal force (preferred)
3. Lethal force if necessary
4. Damage to colony if not contained quickly

**Prevention**:
- Maintain adequate suppression (slaves)
- Keep mood above mental break threshold
- Adequate warden count (1 per 5-10 prisoners/slaves)
- Strong doors, reinforced walls for high-risk inmates

---

## Prison Work Integration

### Pre-Trial: No Work

Prisoners awaiting trial cannot work (RimWorld mechanics):
- Pure cost to colony
- Incentive to process trials quickly
- Encourages efficient justice system

### Post-Conviction: Slave Labor

Slaves work to pay debt:
- Assigned work types via RimWorld slave system
- Any job except skilled labor (configurable)
- Daily labor reduces debt (see [Punishment System](Punishment-System.md))

**Work Efficiency Factors**:
- Slave mood (higher = faster work)
- Slave skills (higher = more value)
- Suppression level (higher = more compliant)
- Health (injuries slow work)
- Traits (Industrious vs Lazy)

---

## Grace Period and Release

### Release Logistics

**When debt paid**:
1. Slave remains in barracks during grace period (10 days)
2. Auto-emancipation queued
3. **Player Options**:
   - Let auto-release proceed (default, 10-day grace)
   - Release immediately (faction bonus)
   - Cancel and keep enslaved (mood penalties, faction loss)

**Post-Release**:
- Ex-slave becomes guest (neutral pawn)
- Leaves colony on their own schedule
- Faction relations improve if timely release

### Holding Past Grace Period

**Consequences** (see [Punishment System](Punishment-System.md)):
- Colonists: -3 mood "Holding freed debtor"
- Ex-slave: -6 mood "Debt paid, still enslaved" (rebellion risk!)
- Alert appears
- Faction relations worsen if held 20+ days

---

## Capacity Planning

### Prisoner Count

**Early Game** (0-5 colonists):
- 1-2 prison cells sufficient
- Share food stockpile with main colony
- Single warden adequate

**Mid Game** (6-15 colonists):
- 3-5 prison cells/barracks
- Dedicated prison food stockpile
- 2 wardens for efficiency

**Late Game** (16+ colonists):
- 6-10+ prison spaces
- Separate wings for different security levels
- 3+ wardens
- Dedicated slave barracks separate from prison

### Warden Efficiency

**Formula**: ~1 warden per 5-10 prisoners/slaves

**Factors**:
- Prison distance from main colony
- Warden movement speed
- Prisoner medical needs (injuries increase workload)
- Slave suppression management time

---

## Integration with Justice System

### Arrest to Release Flow

```
Crime committed
        ↓
Arrested, imprisoned (pre-trial detention)
        ↓
Investigation (prisoner interrogated)
        ↓
Court hearing scheduled
        ↓
Hearing conducted
        ↓
Verdict: Debt assigned
        ↓
Enslaved (or released if no debt)
        ↓
Slave works off debt
        ↓
Debt paid → Grace period (10 days)
        ↓
Auto-emancipation → Released
```

### Case Status and Location

| Case Status | Pawn Location | RimWorld Status |
|-------------|---------------|-----------------|
| Open (Suspected) | Prison cell | Prisoner |
| In Trial | Courtroom (during hearing) | Prisoner (escorted) |
| Convicted (debt > 0) | Slave barracks | Slave |
| Convicted (no debt) | Released | Guest → Leaves colony |
| Pardoned | Released | Guest → Leaves colony |

---

## Translation Keys

```xml
<!-- Prison Setup -->
<LAO_PrisonDesignateRoom>Designate as Prison</LAO_PrisonDesignateRoom>
<LAO_SlaveBarracksDesignate>Designate as Slave Barracks</LAO_SlaveBarracksDesignate>

<!-- Notifications -->
<LAO_PrisonerArrested>{0} arrested and imprisoned. Awaiting trial.</LAO_PrisonerArrested>
<LAO_ConvertedToSlave>{0} convicted and enslaved to work off debt.</LAO_ConvertedToSlave>

<!-- Warnings -->
<LAO_NoPrisonAvailable>No prison room available! Build a prison cell.</LAO_NoPrisonAvailable>
<LAO_NoSlaveBarracksAvailable>No slave barracks available! Designate a room for slaves.</LAO_NoSlaveBarracksAvailable>
```

---

## Future Enhancements

**Planned**:
- Prison quality affects trial outcomes (well-treated prisoners more cooperative)
- Dedicated interrogation rooms (bonus to confession chance)
- Security levels (low/medium/high) with different costs/risks
- Prison labor pre-trial (minor work to offset costs)
- Guard posts and patrols
- Visitor restrictions (family visits, lawyer consultations)

**Under Consideration**:
- Prison riots (mass rebellion event)
- Prison gangs (prisoners organize for mutual protection)
- Corrupt wardens (take bribes, release prisoners)
- Prison economy (cigarettes, contraband trading)
- Solitary confinement (punishment within punishment)
- Work release programs (slaves work in colony during day, return to barracks at night)
