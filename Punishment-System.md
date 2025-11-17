# Punishment System

## Overview

The punishment system in Law and Order uses **debt slavery** as the primary method of justice. After court hearings, convicted criminals are enslaved and must work off their debt through daily labor. This system is inspired by Dwarf Fortress but adapted to RimWorld's economy and slavery mechanics.

## Related Pages
- [Trial System](Trial-System.md) - How punishments are assigned
- [Prison System](Prison-System.md) - Where prisoners are held before/during punishment
- [Social System](Social-System.md) - Mood impacts of punishments

---

## Punishment Philosophy

### Why Debt Slavery?

**Dwarf Fortress Inspiration**:
- DF uses imprisonment, beatings, and hammering
- DF punishment is physical and temporary
- DF has morale consequences for harsh justice

**RimWorld Adaptation**:
- Slavery is core RimWorld mechanic (Ideology DLC)
- Economic punishment fits RimWorld's resource management
- Debt creates measurable progress toward freedom
- Productive punishment (slaves work) vs purely punitive

### Core Principles

1. **Economic Justice**: Crimes have monetary value, repaid through labor
2. **Rehabilitation**: Slaves can earn freedom through work
3. **Transparency**: Debt and repayment visible to player
4. **Consequences**: Both for criminal (enslavement) and colony (labor/morale)

---

## Punishment Types

### Primary: Debt Slavery

**How It Works**:
1. Crime committed (or contraband found)
2. Debt assigned based on severity
3. Court hearing modifies debt (+/- based on quality)
4. Prisoner enslaved if debt > 0
5. Slave works daily, reducing debt
6. Debt reaches 0 → Grace period begins
7. Auto-emancipation after 10 days (or player releases earlier)

**Debt Sources**:
- Contraband possession (capped at 3× market value)
- Crime severity (future: murder, assault, theft)
- Court fines and fees (future)
- Damages owed to victims (future)

### Secondary: Imprisonment (Pre-Trial)

**When Used**:
- Holding prisoners before court hearing
- Temporary detention during investigation
- Cannot work or participate in colony

**Not Permanent**: Imprisonment is transitional, not the punishment itself

### Future: Alternative Punishments

**Planned** (not yet implemented):

**Community Service** (for minor crimes):
- Assigned specific jobs (cleaning, hauling)
- Serves time while remaining colonist
- Lower morale impact

**Banishment** (for unforgivable crimes):
- Pawn exiled from colony
- Faction relations impact
- Permanent solution for troublemakers

**Execution** (for extreme cases):
- Capital punishment for murder, treason
- Severe colony mood impact
- Only with player approval

---

## Debt Calculation

### Contraband-Based Debt

**Current Implementation**:

```csharp
public int CalculateContrabandPenalty(Pawn pawn)
{
    int totalPenalty = 0;

    foreach (var item in pawn.inventory.innerContainer)
    {
        if (IsContraband(item.def))
        {
            var contrabandDef = GetContrabandDefinition(item.def);
            int itemPenalty = contrabandDef.silverPenaltyPerItem * item.stackCount;

            // Cap at 3× market value
            float marketValue = item.def.BaseMarketValue * item.stackCount;
            int maxPenalty = Mathf.RoundToInt(marketValue * 3.0f);
            if (maxPenalty < 10) maxPenalty = 10; // Minimum cap for worthless items

            itemPenalty = Math.Min(itemPenalty, maxPenalty);
            totalPenalty += itemPenalty;
        }
    }

    return totalPenalty;
}
```

**Penalty Caps**:
- Normal items: Maximum = `market value × 3`
- Worthless items (0 value): Minimum = 10 silver
- Prevents exploits (can't assign 10,000 silver for bread)

### Crime-Severity Debt (Future)

**Planned Formula**:

```csharp
public static int CalculateCrimeDebt(Crime crime)
{
    return crime.crimeType switch
    {
        CrimeType.Murder => Rand.Range(500, 1000), // Major crime
        CrimeType.Assault => Mathf.RoundToInt(crime.damageDealt * 5f), // Based on injury
        CrimeType.Theft => Mathf.RoundToInt(crime.stolenValue * 1.5f), // Item value + penalty
        CrimeType.Vandalism => Mathf.RoundToInt(crime.propertyDamage * 1.2f), // Repair cost
        CrimeType.Kidnapping => Mathf.RoundToInt(crime.victim.MarketValue * 2.5f), // Victim's value
        _ => 100 // Default minor fine
    };
}
```

---

## Debt Repayment System

### Daily Payment Processing

**WorldComponent_DebtManager** processes payments once per day:

```csharp
public void ProcessSlaveDebtPayment(Pawn slave)
{
    var debtRecord = DebtUtils.TryGetDebtRecord(slave);
    if (debtRecord == null || debtRecord.CurrentDebt <= 0)
        return;

    // Calculate base payment (35 silver/day)
    float basePayment = 35f;

    // Apply multipliers
    float healthMult = CalculateHealthMultiplier(slave);
    float skillMult = CalculateSkillMultiplier(slave);
    float traitMult = CalculateTraitMultiplier(slave);
    float suppressionMult = CalculateSuppressionMultiplier(slave);
    float hearingMult = debtRecord.repaymentSpeedMultiplier; // From court hearing

    float totalPayment = basePayment * healthMult * skillMult * traitMult * suppressionMult * hearingMult;

    // Pay debt
    debtRecord.PayDebt(totalPayment, "Slave Labor");

    // Check if debt fully paid
    if (debtRecord.CurrentDebt <= 0)
    {
        HandleDebtFullyPaid(slave);
    }
}
```

### Payment Multipliers

**Health Efficiency** (consciousness, downed status):
```csharp
float health = slave.health.capacities.GetLevel(PawnCapacityDefOf.Consciousness);
return health; // 0.0-1.0
```

**Skill Level** (average of work skills):
```csharp
float avgSkill = GetAverageWorkSkills(slave);
if (avgSkill < 5) return 0.7f;      // Low skill
if (avgSkill < 10) return 1.0f;     // Medium skill
if (avgSkill < 15) return 1.3f;     // High skill
return 1.6f;                        // Expert
```

**Traits**:
```csharp
if (slave.story.traits.HasTrait(TraitDefOf.Lazy)) return 0.7f;
if (slave.story.traits.HasTrait(TraitDefOf.Industrious)) return 1.3f;
return 1.0f; // Default
```

**Suppression Level**:
```csharp
float suppression = slave.guest?.Suppression ?? 1.0f;
return 0.5f + (suppression * 0.5f); // 0.5-1.0 range
```

**Hearing Quality** (from court hearing outcome):
- Poor: 0.6x (slow)
- Partial: 1.0x (normal)
- Standard: 1.15x (faster)
- Excellent: 1.4x (fastest)

### Example Calculations

**Scenario 1: Average Slave**
```
Base: 35 silver/day
Health: 100% = ×1.0
Skills: 8 avg = ×1.0 (medium)
Traits: None = ×1.0
Suppression: 80% = ×0.9
Hearing: Standard = ×1.15

Daily payment: 35 × 1.0 × 1.0 × 1.0 × 0.9 × 1.15 = 36.2 silver/day
```

**Scenario 2: Skilled, Motivated Slave (Excellent Hearing)**
```
Base: 35 silver/day
Health: 95% = ×0.95
Skills: 12 avg = ×1.3 (high)
Traits: Industrious = ×1.3
Suppression: 100% = ×1.0
Hearing: Excellent = ×1.4

Daily payment: 35 × 0.95 × 1.3 × 1.3 × 1.0 × 1.4 = 73.3 silver/day
```

**Scenario 3: Poor Quality Hearing, Low Skills**
```
Base: 35 silver/day
Health: 70% = ×0.7
Skills: 3 avg = ×0.7 (low)
Traits: Lazy = ×0.7
Suppression: 40% = ×0.7
Hearing: Poor = ×0.6

Daily payment: 35 × 0.7 × 0.7 × 0.7 × 0.7 × 0.6 = 4.2 silver/day
```

---

## Debt Completion and Release

### Grace Period System

**See complete details in Section 6 of Project_Documentation.md**

**Summary**:
1. Debt reaches 0 → Grace period starts (10 days)
2. Player notified, auto-emancipation queued
3. Slave gains +Catharsis mood buff
4. Player has 10 days to release slave
5. After 10 days:
   - Colonists: -3 mood (holding freed debtor)
   - Slave: -6 mood (rebellion risk!)
   - Alert appears

**Faction Relations**:
- Released 0-2 days: +15 goodwill
- Released 3-10 days: +10 goodwill (grace period)
- Released 11-20 days: +5 goodwill (late)
- Released 21+ days: -5 goodwill (very late, unjust)

---

## Enslavement Process

### Automatic Enslavement

After court hearing, if debt > 0:

```csharp
private void EnslaveDebtor(Pawn debtor)
{
    if (debtor.IsSlaveOfColony)
        return; // Already enslaved

    // Smart delay: Wait for prisoner to settle
    int retryCount = 0;
    const int MAX_RETRIES = 25;

    void TryEnslave()
    {
        retryCount++;

        // Skip checks on final attempt (retry 20+)
        if (retryCount < 20)
        {
            if (debtor.Downed || debtor.InMentalState || debtor.Dead)
            {
                if (retryCount < MAX_RETRIES)
                {
                    // Retry in 2 seconds
                    LongEventHandler.QueueLongEvent(TryEnslave, "Enslave", false, null);
                }
                return;
            }
        }

        // Final attempt: Execute enslavement
        GenGuest.EnslavePrisoner(Find.CurrentMap.mapPawns.FreeColonists.First(), debtor);

        // Notification
        int estimatedDays = EstimateDebtDays(debtor);
        Messages.Message(
            $"{debtor.LabelShort} enslaved to work off {debt} silver debt (est. {estimatedDays} days)",
            debtor,
            MessageTypeDefOf.NeutralEvent
        );
    }

    TryEnslave();
}
```

### Slave Labor

**Work Types Allowed**:
- All standard slave work (hauling, cleaning, construction)
- No skilled labor restrictions
- Daily repayment processed automatically

**Suppression Management**:
- Court hearings provide suppression bonus
- Excellent hearing: +2% suppression
- Standard: +5%
- Partial: +10%
- Poor: +20% (compensates for low morale)

---

## Debt Stress System

### Mood Impact

**See complete details in Section 7 of Project_Documentation.md**

**Summary**: Debt creates situational mood debuff that scales with amount:

| Debt Amount | Mood Penalty | Rebellion Risk |
|-------------|--------------|----------------|
| 0-249 silver | None | None |
| 250-499 silver | -1 | Very Low |
| 500-749 silver | -2 | Low |
| 750-999 silver | -3 | Low-Moderate |
| 1000-1249 silver | -4 | Moderate |
| 1250-1499 silver | -5 | Moderate-High |
| 1500-1749 silver | -6 | High |
| 1750+ silver | -8 (capped) | Very High |

**Purpose**:
- Prevents unlimited debt accumulation
- Creates rebellion risk for excessive debts
- Balances contraband penalty system
- Forces strategic decisions about debt amounts

---

## Pardon System

### Pardoning Criminals

**From Justice UI**:
- Select criminal → "Pardon" button
- All debt instantly paid ("Pardoned by colony")
- Criminal record removed
- If enslaved: Grace period triggered, auto-emancipation queued

**Effect**:
```csharp
private void PardonCriminal()
{
    var debtRecord = DebtUtils.TryGetDebtRecord(selectedCriminal);
    if (debtRecord != null && debtRecord.CurrentDebt > 0)
    {
        // Pay off all debt
        debtRecord.PayDebt(debtRecord.CurrentDebt, "Pardoned by colony");

        // Trigger grace period if enslaved
        if (selectedCriminal.IsSlaveOfColony)
        {
            var debtManager = Find.World.GetComponent<WorldComponent_DebtManager>();
            debtManager?.HandleDebtFullyPaid(selectedCriminal);
        }
    }

    // Remove criminal record
    selectedCriminal.health.RemoveHediff(criminalRecord);
}
```

---

## Integration with Other Systems

### With Trial System
Court hearing → Debt assigned/modified → Enslavement → Daily repayment

### With Grace Period
Debt paid → Grace period starts → Auto-emancipation → Faction relations

### With Social System
Harsh punishments → Colony mood impacts → Affects justice perception

### With Contraband System
Contraband found → Debt calculated → Hearing → Modified debt → Enslavement

---

## DF Comparison

### DF Punishment Types

**From DF research docs**:

**Beating**: Guards deliver unarmed strikes
- Issue: High fatality rate, unintentional deaths
- RimWorld: Not adapted (too lethal, not productive)

**Imprisonment**: Time-based confinement
- Issue: Unproductive, requires feeding
- RimWorld: Used pre-trial only, not primary punishment

**Hammering**: Severe corporal punishment (50 strikes)
- Issue: Almost always fatal, brutal
- RimWorld: Not adapted (too extreme for RimWorld playerbase)

### Why Debt Slavery Instead?

1. **Productivity**: Slaves work, benefiting colony
2. **Measurability**: Clear progress toward freedom
3. **RimWorld Integration**: Uses existing slavery mechanics
4. **Player Agency**: Players decide when to release
5. **Economic Theme**: Fits RimWorld's resource management
6. **Less Lethal**: Slaves don't die from punishment (unless poor conditions)
7. **Rehabilitation**: Path to freedom through work

---

## Future Enhancements

**Planned**:
- Crime-based debt (murder, assault, theft)
- Victim compensation (debt paid to victim's family)
- Community service as alternative to enslavement
- Banishment for repeat offenders
- Execution for capital crimes (player decision)
- Punishment customization (player chooses severity)

**Under Consideration**:
- Corporal punishment (non-lethal beatings)
- Public shaming rituals
- House arrest (restricted movement)
- Mandatory counseling/reformation programs
- Restitution to victims (material goods)
- Conditional release (good behavior early release)
