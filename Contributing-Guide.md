# Contributing Guide

**Last Updated:** 2025-11-16
**Project:** Law and Order - RimWorld Justice Mod

---

## Welcome Contributors!

Thank you for your interest in contributing to Law and Order! This guide will help you understand our development process, code standards, and how to submit quality contributions.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Getting Started](#getting-started)
3. [Development Process](#development-process)
4. [Code Standards](#code-standards)
5. [Pull Request Process](#pull-request-process)
6. [Testing Requirements](#testing-requirements)
7. [Documentation](#documentation)
8. [Reporting Issues](#reporting-issues)

---

## Code of Conduct

### Our Standards

- **Be respectful** of differing viewpoints and experiences
- **Accept constructive criticism** gracefully
- **Focus on what is best** for the project and community
- **Show empathy** towards other community members

### Unacceptable Behavior

- Trolling, insulting/derogatory comments
- Personal or political attacks
- Publishing others' private information
- Other conduct which could reasonably be considered inappropriate

---

## Getting Started

### Prerequisites

Before contributing, ensure you have:

1. ✅ Read `Development-Setup.md` and configured your environment
2. ✅ Reviewed `Architecture-Overview.md` to understand the system
3. ✅ Studied `Code-Patterns.md` for coding standards
4. ✅ Played the mod to understand its mechanics
5. ✅ Checked existing issues for similar work

### Finding Work

**Good First Issues:**
- Look for issues labeled `good-first-issue`
- Documentation improvements
- Translation additions
- Bug fixes with clear reproduction steps

**Feature Requests:**
- Check issues labeled `enhancement`
- Discuss design before implementing
- Ensure it aligns with mod philosophy (see `Design-Philosophy.md`)

**Bug Reports:**
- Issues labeled `bug`
- Verify bug is reproducible
- Check if fix is already in progress

---

## Development Process

### 1. Create an Issue (Optional but Recommended)

Before starting work, create or comment on an issue describing:

- What you plan to implement/fix
- How you plan to approach it
- Any design questions or concerns

**Benefits:**
- Avoid duplicate work
- Get early feedback on approach
- Ensure feature aligns with project goals

### 2. Fork and Branch

```bash
# Fork repository on GitHub
# Clone your fork
git clone https://github.com/YourUsername/Law-and-Order.git
cd Law-and-Order

# Add upstream remote
git remote add upstream https://github.com/OriginalRepo/Law-and-Order.git

# Create feature branch
git checkout -b feature/your-feature-name
```

**Branch Naming:**
- `feature/descriptive-name` - New features
- `bugfix/issue-number-description` - Bug fixes
- `docs/what-changed` - Documentation
- `refactor/what-refactored` - Code improvements

### 3. Develop Your Changes

Follow these guidelines:

**C# Code:**
- Follow patterns in `Code-Patterns.md`
- Add XML documentation to all public members
- Use meaningful variable names
- Keep methods focused and small (< 50 lines preferred)
- Add logging for important operations

**XML Defs:**
- Follow RimWorld XML conventions
- Use 2-space indentation
- Add comments for complex configurations
- Test def loading in-game

**Localization:**
- Add all UI strings to `Languages/English/Keyed/LawAndOrder_Keys.xml`
- Use descriptive key names (e.g., `LAO_Crime_Assault_Label`)
- Provide context comments for translators

### 4. Test Your Changes

**Minimum Testing:**
- ✅ Mod loads without errors
- ✅ Feature works as described
- ✅ No crashes during normal use
- ✅ No errors in Player.log

**Recommended Testing:**
- Test with various colony sizes
- Test with different ideologies
- Test save/load functionality
- Test multiplayer compatibility (if applicable)

See `Testing-Guide.md` for detailed testing procedures.

### 5. Commit Your Changes

**Commit Message Format:**

```
<type>: <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples:**

```
feat: Add interrogation cooldown system

Implements a cooldown period between interrogations to prevent
spam and make the system more balanced. Cooldown duration scales
with social skill difference.

Closes #123
```

```
fix: Prevent crash when pawn dies during investigation

Added null checks in JobDriver_InvestigateCase to handle cases
where the suspect pawn is killed mid-investigation.

Fixes #456
```

**Commit Best Practices:**
- One logical change per commit
- Write clear, descriptive commit messages
- Reference issue numbers when applicable
- Keep commits atomic (can be reverted independently)

### 6. Push and Create Pull Request

```bash
# Push to your fork
git push origin feature/your-feature-name

# Create pull request on GitHub
# Fill out PR template completely
```

---

## Code Standards

### C# Coding Style

**Naming Conventions:**

```csharp
// Classes: PascalCase
public class CrimeDetectionSystem { }

// Methods: PascalCase
public void RecordCrime() { }

// Properties: PascalCase
public int CrimeCount { get; set; }

// Private fields: _camelCase
private int _witnessCount;

// Public fields: camelCase (avoid public fields)
public readonly int maxWitnesses;

// Constants: UPPER_SNAKE_CASE
private const int MAX_EVIDENCE_STRENGTH = 100;

// Local variables: camelCase
var evidenceList = new List<Evidence>();

// Parameters: camelCase
public void ProcessCrime(Pawn perpetrator, Crime crime) { }
```

**Formatting:**

```csharp
// Indentation: 4 spaces (no tabs)
public class ExampleClass
{
    // Braces on new line
    public void ExampleMethod(int parameter)
    {
        if (condition)
        {
            // Code here
        }
        else
        {
            // Code here
        }
    }

    // Single-line if acceptable for simple cases
    if (simple) return;

    // Use meaningful names
    var activeCrimes = GetCrimesByState(CrimeVisibilityState.Suspected);

    // Max line length: 120 characters
    var result = LongMethodName(parameter1, parameter2, parameter3);
}
```

**Documentation:**

```csharp
/// <summary>
/// Records a crime with automatic witness detection via Fog of War.
/// </summary>
/// <param name="perpetrator">The pawn who committed the crime.</param>
/// <param name="crimeType">Type of crime committed.</param>
/// <param name="location">Location where crime occurred.</param>
/// <param name="map">Map where crime occurred.</param>
/// <returns>The created crime instance, or null if recording failed.</returns>
/// <remarks>
/// This method automatically:
/// - Detects witnesses using Fog of War
/// - Calculates evidence strength
/// - Assigns initial state (Hidden or Suspected)
/// - Creates criminal case if witnessed
/// </remarks>
public static Crime RecordCrime(
    Pawn perpetrator,
    CrimeType crimeType,
    IntVec3 location,
    Map map)
{
    // Implementation
}
```

### XML Coding Style

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
  <!-- 2-space indentation -->
  <CrimeTypeDef>
    <defName>LAO_Assault</defName>
    <label>assault</label>
    <description>Physical attack on another pawn.</description>

    <!-- Comments for complex sections -->
    <severity>
      <min>1</min>
      <max>5</max>
    </severity>

    <!-- Group related elements -->
    <penalties>
      <imprisonment>3</imprisonment>
      <fine>500</fine>
    </penalties>
  </CrimeTypeDef>
</Defs>
```

### File Organization

```
Source/
├── CrimeDetection/        # Crime detection and recording
├── Investigation/         # Investigation and interrogation
├── Justice/              # Case management and convictions
├── Punishment/           # Punishment execution
├── Infiltration/         # Hidden identity and false accusations
├── UI/                   # User interface
├── Utils/                # Utility classes
├── Patches/              # Harmony patches
├── Components/           # Map and World components
└── Defs/                 # Def classes (DefOf)
```

---

## Pull Request Process

### 1. PR Template

When creating a PR, fill out the template completely:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
How was this tested?

## Checklist
- [ ] Code follows style guidelines
- [ ] Added XML documentation
- [ ] Updated localization keys
- [ ] Tested in-game
- [ ] No errors in Player.log
- [ ] Updated documentation (if applicable)

## Screenshots (if applicable)
Add screenshots showing changes

## Related Issues
Fixes #123
```

### 2. Review Process

**What Reviewers Check:**

1. **Code Quality**
   - Follows code standards
   - Well-documented
   - No obvious bugs
   - Efficient implementation

2. **Functionality**
   - Works as described
   - No unintended side effects
   - Handles edge cases
   - Doesn't break existing features

3. **Design**
   - Fits mod architecture
   - Aligns with design philosophy
   - Properly uses existing systems
   - Doesn't introduce tech debt

4. **Testing**
   - Adequate testing performed
   - Test scenarios described
   - Edge cases considered

**Review Timeline:**
- Initial review: Within 3-5 days
- Feedback rounds: 1-3 days
- Merge decision: After 2+ approvals

### 3. Addressing Feedback

**When you receive feedback:**

1. Read all comments carefully
2. Ask questions if anything is unclear
3. Make requested changes
4. Push new commits to the same branch
5. Respond to each comment when addressed

**Example Response:**

```
> Consider caching this result for performance

Good catch! I've added caching with a 250-tick TTL. Pushed in commit abc123.
```

### 4. Merge Process

**After approval:**

1. Ensure all checks pass
2. Resolve any merge conflicts
3. Squash commits if requested
4. Maintainer will merge

**Your branch will be:**
- Merged via "Squash and merge" (typically)
- Or "Merge commit" for large features
- Deleted after merge

---

## Testing Requirements

### Minimum Testing

**Before submitting PR:**

1. ✅ **Build Test**
   - Project builds without errors
   - No compiler warnings (or justified)

2. ✅ **Load Test**
   - Mod loads in RimWorld
   - No errors on startup
   - Appears in mod list correctly

3. ✅ **Functionality Test**
   - Feature works as described
   - No obvious bugs
   - No errors during use

4. ✅ **Log Test**
   - No errors in Player.log
   - Only expected warnings
   - Clean shutdown

### Recommended Testing

**For quality contributions:**

1. **Save/Load Test**
   - Feature survives save/load cycle
   - No corruption or data loss

2. **Performance Test**
   - No significant FPS drops
   - Reasonable memory usage
   - No infinite loops

3. **Compatibility Test**
   - Works with HugsLib
   - Works with Real Fog of War
   - Works with Ideology (if applicable)

4. **Edge Case Test**
   - Pawn dies mid-operation
   - Pawn leaves map
   - Multiple simultaneous operations
   - Large colony stress test

See `Testing-Guide.md` for detailed procedures.

---

## Documentation

### When Documentation is Required

**You MUST update documentation for:**

- New features (add to wiki pages)
- API changes (update `Technical-Specifications.md`)
- New patterns (add to `Code-Patterns.md`)
- Setup changes (update `Development-Setup.md`)
- Breaking changes (update `Changelog.md`)

### Documentation Standards

**Code Documentation:**
```csharp
/// <summary>
/// Clear, concise summary of what this does.
/// </summary>
/// <param name="name">Description of parameter</param>
/// <returns>Description of return value</returns>
/// <remarks>
/// Additional notes, usage examples, warnings
/// </remarks>
```

**Wiki Documentation:**
- Clear headings and structure
- Code examples for technical content
- Screenshots for UI changes
- Links to related pages

**Changelog:**
```markdown
## [Version] - Date

### Added
- New feature description

### Changed
- What changed and why

### Fixed
- Bug fix description

### Breaking Changes
- What breaks and how to migrate
```

---

## Reporting Issues

### Before Creating an Issue

1. **Search existing issues** - Your issue may already exist
2. **Check documentation** - May be answered in wiki
3. **Update to latest version** - Bug may be fixed
4. **Verify it's this mod** - Test with only this mod enabled

### Bug Report Template

```markdown
**Bug Description**
Clear description of the bug

**Steps to Reproduce**
1. Start new game
2. Do action X
3. See error

**Expected Behavior**
What should happen

**Actual Behavior**
What actually happens

**Environment**
- RimWorld Version: 1.6.1234
- Mod Version: 1.2.3
- Other Mods: List if relevant

**Log File**
Attach Player.log or paste relevant sections

**Screenshots**
If applicable

**Save File**
If possible, upload save that reproduces issue
```

### Feature Request Template

```markdown
**Feature Description**
What feature you want

**Use Case**
Why this feature is needed

**Proposed Implementation**
How you think it could work (optional)

**Alternatives Considered**
Other ways to achieve this goal

**Additional Context**
Any other relevant information
```

---

## Special Contribution Types

### Translations

**To add a translation:**

1. Fork repository
2. Copy `Languages/English/` to `Languages/YourLanguage/`
3. Translate all keys in XML files
4. Test in-game with your language selected
5. Submit PR with translation

**Translation Guidelines:**
- Maintain consistent tone
- Respect game's terminology
- Test all strings in-game
- Include translator credits

### Documentation

**Documentation improvements welcomed:**

- Fixing typos and grammar
- Clarifying confusing sections
- Adding examples
- Improving organization
- Translating documentation

**Process:**
- Edit wiki pages directly
- Or submit PR with markdown files
- No special testing needed (just proofread)

### Art and Assets

**Contributions accepted:**

- Icons for crime types
- UI graphics
- Mod preview image
- Promotional materials

**Requirements:**
- Original work or proper licensing
- Appropriate resolution
- Fits RimWorld's art style
- PNG format preferred

---

## Communication

### Where to Discuss

- **GitHub Issues**: Bug reports, feature requests
- **GitHub Discussions**: General questions, ideas
- **Discord** (if available): Real-time chat
- **Steam Workshop Comments**: User feedback

### Response Times

**Maintainers aim to:**
- Acknowledge issues within 3 days
- Review PRs within 5 days
- Answer questions within 2 days

**But remember:**
- This is a volunteer project
- Maintainers have other commitments
- Patience is appreciated

---

## Recognition

### Contributors

All contributors will be:

- Listed in `Credits.md`
- Mentioned in release notes
- Credited in About.xml (for significant contributions)

### Becoming a Maintainer

After consistent, quality contributions, you may be invited to become a maintainer with:

- Commit access
- Review privileges
- Release management access

---

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (typically MIT or similar).

---

## Questions?

**Not sure about something?**

- Check existing documentation first
- Ask in GitHub Discussions
- Comment on related issues
- Reach out to maintainers

**We're here to help!** Don't be afraid to ask questions.

---

## Thank You!

Your contributions make this mod better for everyone. Whether you're fixing a typo, adding a feature, or reporting a bug - **thank you for your time and effort!**

Happy modding! 🎮
