# UI Guide

This guide explains all user interface elements in the Law and Order mod and how to use them effectively.

## Main Tabs

### Law and Order Tab

**Location**: Main bottom menu (added by mod)

**Sections**:

#### Crime Log
**Purpose**: View all detected crimes

**Information Displayed**:
- Crime type
- Victim (if applicable)
- Suspected criminal
- Witnesses
- Date and time
- Current status (Investigating, Resolved, Unsolved)

**Actions Available**:
- View crime details
- Initiate investigation
- Review evidence
- Convict or dismiss

**Filters**:
- By crime type
- By status (open/closed)
- By date range
- By criminal
- By witness

#### Evidence View
**Purpose**: Review collected evidence for cases

**Evidence Cards Display**:
- Evidence type (Testimony, Clue, Confession)
- Quality rating (Strong, Moderate, Weak)
- Age/decay status
- Source (who provided it)
- Related crime

**Actions**:
- Examine detailed evidence
- Link evidence to suspects
- Prioritize evidence collection
- Archive old evidence

#### Active Investigations
**Purpose**: Manage ongoing investigations

**Shows**:
- Assigned investigators
- Cases being worked
- Progress indicators
- Next actions needed

**Management**:
- Assign/reassign investigators
- Prioritize cases
- Request interrogations
- Close investigations

## Inspector Windows

### Crime Detail Window

**Opened By**: Clicking on crime in Crime Log

**Information Sections**:

**Crime Summary**:
- Full crime description
- Location on map (clickable)
- Date and time
- Crime severity rating

**Involved Parties**:
- Victim (if applicable)
- Suspected criminal(s)
- Witnesses (with reliability rating)

**Evidence List**:
- All associated evidence
- Quality indicators
- Collection timestamps
- Evidence chains

**Investigation Status**:
- Current phase
- Assigned investigator
- Time spent investigating
- Recommended next steps

**Actions**:
- Begin/continue investigation
- Assign investigator
- Schedule interrogation
- Convict suspect
- Dismiss case
- Add notes

### Evidence Inspector

**Opened By**: Clicking on evidence in Evidence View

**Details Shown**:

**Evidence Profile**:
- Type and description
- Discovery time and location
- Collector information
- Current quality (with decay indicator)

**Reliability Assessment**:
- Source credibility
- Supporting evidence
- Contradicting evidence
- Confidence rating

**Links**:
- Related crimes
- Connected suspects
- Other supporting evidence
- Timeline position

**Technical Data** (for modders/detailed players):
- Evidence ID
- Quality modifiers
- Decay rate
- Collection skills used

### Suspect Profile

**Opened By**: Clicking on suspected criminal's name

**Profile Sections**:

**Basic Information**:
- Name and background
- Current status
- Location
- Assigned work

**Criminal Record**:
- Past crimes (if any)
- Previous convictions
- Punishments served
- Rehabilitation status

**Current Accusations**:
- All crimes suspected of
- Evidence against them
- Witness statements
- Interrogation status

**Social Context**:
- Relationships with victims
- Relationships with witnesses
- Enemies who might lie
- Friends who might protect

**Investigation Notes**:
- Player-added notes
- Investigator observations
- Interrogation results
- Behavioral patterns

## Investigation Interface

### Assign Investigator Dialog

**Purpose**: Assign colonist to investigate crime

**Colonist List Shows**:
- Name and current activity
- Investigation skill level
- Social skills (for interrogation)
- Current workload
- Success rate on past investigations

**Filters**:
- By skill level
- By availability
- By social ability
- Show only wardens

**Actions**:
- Assign to case
- Assign to multiple cases
- Set priority
- Remove from case

### Interrogation Scheduler

**Purpose**: Queue interrogations of suspects

**Interface Elements**:

**Suspect Selection**:
- List of all suspects
- Priority indicators
- Previous interrogation results
- Interrogation difficulty estimate

**Interrogator Selection**:
- Available interrogators
- Social skill levels
- Success rates
- Current assignments

**Facility Selection**:
- Available interrogation rooms
- Room quality bonuses
- Current occupancy
- Location on map

**Schedule**:
- Time slot selection
- Duration estimate
- Conflict warnings
- Auto-scheduling option

### Trial Interface *(Coming in Phase 3)*

**Purpose**: Conduct formal trial for serious crimes

**Planned Features**:
- Evidence presentation view
- Witness testimony sequence
- Defense arguments
- Verdict voting
- Sentencing options

## Evidence Collection

### Clue Markers

**Visual Indicators**:
- **Green outline**: Fresh evidence (collect soon)
- **Yellow outline**: Aging evidence (collect now)
- **Red outline**: Degrading evidence (collect immediately)
- **Gray outline**: Old evidence (minimal value)

**Hover Tooltip Shows**:
- Evidence type
- Estimated value
- Decay percentage
- Related crime

**Actions**:
- Click to prioritize collection
- Right-click to ignore
- Ctrl+click to view in evidence log

### Evidence Collection Gizmo

**Appears On**: Colonists with Investigation work type

**Shows**:
- Current evidence being collected
- Collection progress bar
- Quality being preserved
- Special collection bonuses

**Actions**:
- Force collect specific evidence
- Abandon current collection
- Auto-collect nearby evidence

## Conviction Interface

### Conviction Dialog

**Opened**: When ready to convict/dismiss suspect

**Evidence Review**:
- All evidence summarized
- Strength assessment
- Confidence percentage
- Conflicting evidence highlighted

**Conviction Options**:
- **Convict**: Proceed to sentencing
- **Dismiss**: Close case, clear suspect
- **Continue Investigation**: Get more evidence
- **Defer Judgment**: Decide later

**Risk Assessment**:
- Chance of false conviction
- Morale impact if wrong
- Morale impact if correct
- Colony trust effects

### Sentencing Dialog

**Opened**: After conviction

**Punishment Options**:
- Warning (no penalty)
- Arrest (hours of confinement)
- Imprisonment (days/weeks)
- *(More options in future phases)*

**Impact Preview**:
- Criminal's mood effect
- Victim satisfaction
- Colony morale impact
- Witness stress levels

**Recommendations**:
- Based on crime severity
- Based on ideology
- Based on past sentences
- Based on colony stability

## Prison Management

### Prison Cell Inspector

**Shows for each cell**:
- Occupant (if any)
- Cell quality rating
- Amenities present
- Mood impact on prisoner

**Management**:
- Assign prisoner to cell
- Upgrade cell facilities
- Set recreation access
- Configure food quality

### Prisoner Status

**For each prisoner shows**:
- Sentence remaining
- Mood and needs
- Rehabilitation progress
- Escape risk assessment

**Actions**:
- Release early
- Transfer cell
- Adjust amenities
- Schedule counseling

## Notifications and Alerts

### Crime Notifications

**When crime detected**:
- Pop-up notification
- Letter describing crime
- Map marker at location
- Crime log entry created

**Configurable**:
- Notification for all crimes
- Only serious crimes
- Only crimes needing player action
- Disable notifications

### Investigation Alerts

**Alerts trigger when**:
- Investigation completes
- Evidence about to decay
- Interrogation finished
- Strong evidence found
- Case ready for trial

**Alert Types**:
- **Urgent** (red): Immediate action needed
- **Important** (yellow): Action needed soon
- **Info** (blue): FYI, no action required

### Morale Warnings

**Warns about**:
- Colony trust declining
- Witness stress building
- Tantrum spiral risk
- False conviction suspected

## Map Overlays

### Crime Scene Overlay

**Toggle**: Click overlay button in Law and Order tab

**Shows**:
- Crime locations (color-coded by severity)
- Evidence locations
- Witness positions at time of crime
- Suspect last known positions

**Uses**:
- Visualize crime patterns
- Identify high-crime areas
- Plan security improvements
- Understand crime scenarios

### Investigation Overlay

**Shows**:
- Active investigation areas
- Investigator patrol routes
- Uncollected evidence
- Witness coverage gaps

## Settings and Configuration

### Mod Settings

**Access**: Options → Mod Settings → Law and Order

**Categories**:

**Crime Detection**:
- Witness sensitivity
- Evidence spawn rate
- Clue decay speed
- Auto-dismiss old cases

**Investigation**:
- Auto-assign investigators
- Interrogation success modifiers
- Evidence quality thresholds
- Investigation time limits

**Trials and Punishment**:
- Require trials for serious crimes
- Auto-convict minor crimes
- Default punishment severities
- Prison quality requirements

**UI Preferences**:
- Notification frequencies
- Alert priorities
- Overlay defaults
- Color schemes

**Performance**:
- Evidence cleanup frequency
- Max tracked cases
- Investigation tick rate
- Social calculation frequency

## Tooltips and Information

### Hover Tooltips

**Available On**:
- All crime entries (shows quick summary)
- Evidence pieces (shows quality and source)
- Suspects (shows accusation summary)
- Witnesses (shows reliability rating)

**Hold Shift** for:
- Detailed statistics
- Technical information
- Modding data
- Debug info

### Info Panels

**Right-click on**:
- Crimes: Opens detailed crime inspector
- Evidence: Opens evidence analysis
- Colonists: Shows criminal/witness history
- Cells: Shows quality breakdown

## Keyboard Shortcuts

**Global Shortcuts**:
- `L`: Open Law and Order tab
- `Shift+L`: Open crime log only
- `Ctrl+L`: Open active investigations

**In Crime Log**:
- `Arrow keys`: Navigate crimes
- `Enter`: Open selected crime details
- `I`: Begin investigation
- `C`: Convict suspect
- `D`: Dismiss case

**In Evidence View**:
- `F`: Filter by type
- `S`: Sort by quality/age
- `Space`: Toggle linked evidence

**In Map View**:
- `Alt+C`: Toggle crime scene overlay
- `Alt+E`: Toggle evidence markers
- `Alt+I`: Toggle investigation overlay

## Tutorial Popups

**First time features appear**:
- Crime detected: Explains crime log
- Evidence spawns: Explains collection
- Investigation available: Explains investigator assignment
- Trial ready: Explains conviction process
- Prisoner taken: Explains prison management

**Can be**:
- Disabled in settings
- Reset to show again
- Exported to text file

## Accessibility Features

**Color Blind Modes**:
- Evidence quality uses symbols + colors
- Crime severity uses icons + colors
- Status indicators use shapes + colors

**Screen Reader Support**:
- All UI elements labeled
- Important events announced
- Evidence descriptions read aloud

**Customizable**:
- Font sizes
- Contrast levels
- Animation speeds
- Sound notifications

## Troubleshooting UI Issues

**UI not appearing**:
- Check mod load order
- Verify Real Fog of War is active
- Restart game
- Check error logs

**Missing information**:
- Some data requires investigation
- Fog of War hides un-observed details
- This is intentional for imperfect information

**Performance issues**:
- Reduce max tracked cases
- Increase evidence cleanup frequency
- Disable overlays when not needed
- Lower investigation tick rate

## Future UI Additions

### Planned for Phase 2-3:
- Full interrogation interface
- Trial courtroom view
- Jury selection interface
- Evidence presentation theater

### Planned for Phase 6:
- Infiltrator tracking
- Counter-intelligence dashboard
- Corruption detection tools
- Network analysis visualization

## Tips for Effective UI Use

**Daily workflow**:
1. Check crime log for new crimes
2. Review evidence decay warnings
3. Monitor active investigations
4. Process ready-for-trial cases
5. Check prison statuses

**Investigation workflow**:
1. Open crime from notification
2. Review evidence quality
3. Assign investigator
4. Monitor progress
5. Interrogate when ready
6. Convict with strong evidence

**Organization tips**:
- Use filters to focus on urgent cases
- Add notes to complex investigations
- Archive solved cases regularly
- Mark suspicious colonists
- Track repeat offenders

**Performance tips**:
- Close inspectors when done
- Disable unused overlays
- Auto-archive old cases
- Limit active investigations to 3-5
