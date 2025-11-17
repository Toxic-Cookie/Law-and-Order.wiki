# Game Systems Overview

Law and Order consists of several interconnected systems that work together to create a comprehensive crime and justice framework for RimWorld.

## System Architecture

The mod is built on a foundation of interconnected systems that mirror Dwarf Fortress's complexity while adapting to RimWorld's mechanics.

### Core Systems

#### 1. Crime Detection System
**Purpose**: Identify and record criminal activity within the colony

**Key Components**:
- **Witness-based detection**: Crimes only recorded if colonists see them
- **Real Fog of War integration**: Uses line-of-sight for witness detection
- **Crime state tracking**: Visible, Hidden, Caught states
- **Criminal records**: Persistent tracking of offenses

**How It Works**:
- Crime occurs within game world
- Colonist must have line of sight to detect
- Witness automatically reports to authorities
- Crime record created with witness information
- Evidence spawns at crime scene

See: [Crime Detection](Crime-Detection)

#### 2. Evidence System
**Purpose**: Physical and testimonial proof for investigations

**Evidence Types**:
- **Testimony**: Witness statements (reliability varies)
- **Clues**: Physical evidence at crime scenes
- **Confessions**: Obtained through interrogation
- **Circumstantial**: Patterns and behaviors

**Evidence Mechanics**:
- Spawns at crime location
- Degrades over time
- Quality affects conviction strength
- Must be collected by investigators

**Evidence Flow**:
1. Crime occurs
2. Clues spawn nearby
3. Investigators collect clues
4. Evidence analyzed for trial
5. Used to determine guilt/innocence

See: [Evidence System](Evidence-System), [Clue System](Clue-System)

#### 3. Investigation System
**Purpose**: Uncover truth about crimes through active inquiry

**Investigation Methods**:
- **Evidence collection**: Gather physical clues
- **Witness interviews**: Question observers
- **Interrogation**: Extract confessions from suspects
- **Analysis**: Connect evidence to suspects

**Investigator Role**:
- Dedicated colonists with Investigation work type
- Social skills determine interrogation success
- Intellectual skills affect analysis quality
- Can be corrupted by clever criminals

**Investigation Outcomes**:
- Strong case (multiple evidence types)
- Weak case (limited evidence)
- Conflicting evidence (requires judgment)
- Unsolved (insufficient evidence)

See: [Investigation System](Investigation-System)

#### 4. Interrogation System *(Phase 2 - In Development)*
**Purpose**: Extract information from suspects through questioning

**Planned Features**:
- Social skill-based success chance
- Resistance based on suspect traits
- Risk of false confessions
- Possibility of interrogator corruption
- Multiple interrogation techniques

**Interrogation Flow**:
1. Assign investigator to suspect
2. Bring suspect to interrogation room
3. Social skill check occurs
4. Success: Confession or intelligence
5. Failure: No information
6. Critical failure: Investigator corrupted

See: [Interrogation System](Interrogation-System)

#### 5. Trial System *(Phase 3 - In Development)*
**Purpose**: Formal process for determining guilt and punishment

**Planned Components**:
- Evidence presentation
- Witness testimony
- Defense representation
- Verdict determination
- Sentencing phase

**Trial Types**:
- Summary judgment (minor crimes)
- Full trial (serious crimes)
- Appeals process
- Public vs private trials

See: [Trial System](Trial-System)

#### 6. Punishment System
**Purpose**: Administer consequences for convicted criminals

**Current Punishments**:
- **Warning**: Official record, no penalty
- **Arrest**: Temporary confinement (hours)
- **Imprisonment**: Extended confinement (days/weeks)

**Planned Punishments**:
- **Corporal punishment**: Non-lethal beating
- **Hard labor**: Work details for prisoners
- **Exile**: Permanent removal from colony
- **Execution**: Death penalty for capital crimes

**Punishment Factors**:
- Crime severity
- Evidence strength
- Ideology preferences
- Repeat offender status
- Colony morale considerations

See: [Punishment System](Punishment-System)

#### 7. Prison System
**Purpose**: Manage imprisoned colonists and prisoners

**Prison Facilities**:
- Cell quality affects prisoner mood
- Amenities reduce mental break risk
- Security levels for different threat levels
- Work programs for rehabilitation

**Prison Management**:
- Warden assignments
- Food and care delivery
- Recreation access
- Social interaction policies

See: [Prison System](Prison-System)

#### 8. Social System Integration
**Purpose**: Connect justice to colony social dynamics

**Social Factors**:
- **Witness reliability**: Enemies lie, friends protect
- **Punishment reactions**: Friends angered, enemies pleased
- **Corruption susceptibility**: Relationships affect turning
- **Morale cascades**: Justice affects colony-wide mood

**Social Outcomes**:
- False accusations from grudges
- Tantrum spirals from harsh justice
- Trust erosion from wrong convictions
- Colony cohesion from fair justice

See: [Social System](Social-System)

### Supporting Systems

#### Crime State Tracking
Crimes transition through states:
- **Hidden**: Occurred but unwitnessed
- **Visible**: Witnessed and reported
- **Under Investigation**: Being actively investigated
- **Resolved**: Convicted or dismissed
- **Unsolved**: Investigation concluded without conviction

See: [Crime State System](Crime-State-System)

#### Criminal Records
Persistent tracking of:
- All crimes committed (witnessed or not)
- Convictions and acquittals
- Punishments served
- Repeat offender status
- Rehabilitation progress

#### Evidence Decay
Time-based degradation:
- Fresh evidence (0-6 hours): Full quality
- Aging evidence (6-24 hours): Reduced quality
- Old evidence (24+ hours): Minimal quality
- Weather effects accelerate decay
- Indoor evidence protected

#### Morale Impact System
Justice affects colony mood:
- **Victims want justice**: Unhappy if none delivered
- **Criminals resent punishment**: Mood penalty
- **Witnesses stressed by brutality**: Harsh punishment spreads stress
- **Colony trust**: Fair justice builds trust, unfair erodes it

## System Interconnections

### Investigation → Trial → Punishment Flow

```
Crime Detected (Witness System)
        ↓
Evidence Generated (Clue Spawning)
        ↓
Investigation Initiated (Investigator Assignment)
        ↓
Evidence Collected (Clue Gathering)
        ↓
Interrogation Conducted (Social Checks)
        ↓
Trial Held (Evidence Presentation)
        ↓
Verdict Determined (Guilt/Innocence)
        ↓
Punishment Assigned (If Convicted)
        ↓
Sentence Served (Prison/Punishment)
        ↓
Social Consequences (Morale Impact)
```

### Evidence Quality Determination

```
Strong Evidence = Multiple Witnesses + Physical Clues + Confession
Moderate Evidence = Multiple Witnesses OR Confession + Physical Clues
Weak Evidence = Single Witness OR Physical Clues Only
Very Weak Evidence = Circumstantial Only
```

### Morale Cascade System

```
Harsh Punishment Administered
        ↓
Witnesses Become Stressed
        ↓
Stress Triggers Mental Breaks
        ↓
Mental Breaks Cause Crimes
        ↓
More Crimes Need Punishment
        ↓
[TANTRUM SPIRAL]
```

## Phase Implementation Status

### Phase 0: Foundation (Complete)
- [x] Crime state system
- [x] Basic trial mechanics
- [x] Evidence system framework
- [x] Clue spawning and collection

### Phase 1: Investigation (Partial)
- [x] Evidence collection mechanics
- [x] Clue degradation system
- [x] Crime detection via witnesses
- [ ] Full interrogation system
- [ ] Investigator corruption

### Phase 2: Interrogation (Planned)
- [ ] Social skill-based interrogation
- [ ] Confession extraction
- [ ] False confessions
- [ ] Interrogator corruption mechanics

### Phase 3: Trials (Planned)
- [ ] Trial system framework
- [ ] Evidence presentation
- [ ] Verdict determination
- [ ] Public vs private trials

### Phase 4: Advanced Justice (Planned)
- [ ] Expanded punishment options
- [ ] Hard labor system
- [ ] Rehabilitation mechanics
- [ ] Appeal process

### Phase 5: Social Integration (Planned)
- [ ] False accusation mechanics
- [ ] Witness reliability system
- [ ] Social manipulation
- [ ] Trust/reputation tracking

### Phase 6: Infiltration (Planned)
- [ ] Enemy agent infiltration
- [ ] Sleeper agent mechanics
- [ ] Official corruption
- [ ] Counter-intelligence gameplay

See: [Implementation Roadmap](Implementation-Roadmap), [Current Status](Current-Status)

## Design Philosophy Integration

All systems designed around core principles:

**1. Imperfect Information**
- Fog of War required for genuine uncertainty
- Witnesses may lie or be mistaken
- Evidence incomplete or misleading
- Players must investigate actively

**2. Systemic Injustice**
- False accusations possible
- Wrong people convicted sometimes
- System has flaws intentionally
- Emergent drama from imperfection

**3. Investigation Gameplay**
- Active player engagement required
- Detective work, not automation
- Skill checks matter
- Mistakes have consequences

**4. Cascading Consequences**
- Justice affects colony mood
- Harsh punishment creates problems
- Social networks propagate effects
- Can trigger colony-wide crises

See: [Design Philosophy](Design-Philosophy)

## Integration with RimWorld Systems

### Vanilla Systems Used
- **Mood system**: Punishment and justice affect colonist happiness
- **Social system**: Relationships influence witness reliability
- **Work priorities**: Investigation is a work type
- **Health system**: Injuries from punishment tracked
- **Prison system**: Extended with quality and rehabilitation
- **Mental breaks**: Tantrum crimes trigger justice system

### New Systems Added
- **Crime state tracking**
- **Evidence mechanics**
- **Investigation workflow**
- **Trial process**
- **Witness reliability**
- **Criminal records**

### Modified Systems
- **Fog of War dependency**: Crime detection requires line of sight
- **Warden role**: Expanded to include investigation
- **Prison quality**: Affects rehabilitation and recidivism

## Getting Started with Each System

**New Player Recommended Path**:
1. Start with **Crime Detection** - understand how crimes are discovered
2. Learn **Evidence System** - collect and preserve clues
3. Practice **Investigation** - gather evidence and build cases
4. Master **Punishment** - balance justice with colony morale
5. Optimize **Prison Management** - build quality facilities
6. Explore **Social Dynamics** - understand false accusations
7. Prepare for **Infiltration** - counter-intelligence gameplay

**Experienced Player Path**:
1. Read **Technical Specifications** for deep mechanics
2. Study **Phase Documentation** for implementation details
3. Review **Code Patterns** for modding reference
4. Experiment with **Edge Cases** for emergent gameplay

## Performance Considerations

**System Impact**:
- Crime detection: Low (event-driven)
- Evidence tracking: Low-Medium (degrades over time)
- Investigation: Low (player-initiated)
- Trial system: Low (infrequent events)
- Social calculations: Medium (relationship checks)

**Optimization Tips**:
- Evidence auto-cleans after full decay
- Crime records archived after resolution
- Investigation pauses when no active cases
- Social checks cached between updates

## Troubleshooting Common Issues

**Crimes not detected**:
- Verify Real Fog of War is active
- Check for witnesses (line of sight required)
- Ensure witness has "witness crimes" capacity

**Evidence disappearing**:
- Evidence degrades naturally over time
- Investigate quickly after crimes
- Outdoor evidence affected by weather

**Investigation not progressing**:
- Assign colonists to Investigation work type
- Check investigator social skills
- Ensure interrogation room available

**Morale spiraling**:
- Reduce punishment severity
- Improve prison quality
- Address underlying stress sources
- This is intentional design - manage carefully

## Further Reading

**Core Systems**:
- [Crime Detection](Crime-Detection) - How crimes are discovered
- [Evidence System](Evidence-System) - Physical proof mechanics
- [Investigation System](Investigation-System) - Uncovering truth
- [Trial System](Trial-System) - Conviction process
- [Punishment System](Punishment-System) - Consequences
- [Social System](Social-System) - Relationship impacts

**Advanced Topics**:
- [Phase 6 Blueprint](Phase-6-Blueprint) - Infiltration mechanics
- [Technical Specifications](Technical-Specifications) - Deep dive
- [Architecture Overview](Architecture-Overview) - Code structure

**Reference**:
- [Current Status](Current-Status) - What's implemented now
- [Implementation Roadmap](Implementation-Roadmap) - Future plans
- [Design Philosophy](Design-Philosophy) - Why we built it this way
