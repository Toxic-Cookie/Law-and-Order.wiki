# Development Setup Guide

**Last Updated:** 2025-11-16
**Target:** RimWorld 1.6
**Required Tools:** Visual Studio 2022, .NET Framework 4.8, RimWorld 1.6

---

## Quick Start

### Prerequisites Checklist

- [ ] Windows 10/11 (64-bit)
- [ ] Visual Studio 2022 Community (or higher)
- [ ] .NET Framework 4.8 SDK
- [ ] RimWorld 1.6 (Steam version recommended)
- [ ] Git for Windows
- [ ] Text editor (VS Code recommended for XML)

### Time Estimate

- Fresh setup: 30-60 minutes
- Experienced setup: 10-15 minutes

---

## 1. Install Required Software

### 1.1 Visual Studio 2022

**Download:** https://visualstudio.microsoft.com/downloads/

**Required Workloads:**
- .NET desktop development
- .NET Framework 4.8 targeting pack

**Installation Steps:**
1. Run Visual Studio Installer
2. Select ".NET desktop development"
3. In "Individual components" tab, ensure:
   - .NET Framework 4.8 SDK
   - .NET Framework 4.8 targeting pack
   - NuGet package manager
4. Install (requires ~5 GB disk space)

### 1.2 RimWorld 1.6

**Steam Path (Typical):**
```
C:\Program Files (x86)\Steam\steamapps\common\RimWorld
```

**Verify Installation:**
```
RimWorld/
├── RimWorldWin64.exe
├── RimWorldWin64_Data/
│   └── Managed/
│       ├── Assembly-CSharp.dll
│       ├── UnityEngine.dll
│       └── ...
└── Mods/
```

### 1.3 Git for Windows

**Download:** https://git-scm.com/download/win

**Configuration:**
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

---

## 2. Clone Repository

### 2.1 Clone via Git

```bash
cd C:\Users\YourName\source\repos
git clone https://github.com/YourUsername/Law-and-Order.git
cd Law-and-Order
```

### 2.2 Repository Structure

```
Law-and-Order/
├── Law and Order/
│   ├── Source/              # C# source code
│   ├── Assemblies/          # Compiled DLLs
│   ├── Defs/                # XML definitions
│   ├── Languages/           # Translations
│   ├── About/               # Mod metadata
│   ├── llms/                # LLM documentation
│   └── Law and Order.csproj
└── README.md
```

---

## 3. Configure Build Environment

### 3.1 Set RimWorld Path

**Option A: Environment Variable (Recommended)**

1. Open System Properties → Advanced → Environment Variables
2. Add User Variable:
   - Name: `RIMWORLD_DIR`
   - Value: `C:\Program Files (x86)\Steam\steamapps\common\RimWorld`

**Option B: Edit .csproj Directly**

Open `Law and Order/Law and Order.csproj` and modify:

```xml
<PropertyGroup>
  <RimWorldDir>C:\Program Files (x86)\Steam\steamapps\common\RimWorld</RimWorldDir>
</PropertyGroup>
```

### 3.2 Verify References

**Required DLL References:**

```xml
<ItemGroup>
  <Reference Include="Assembly-CSharp">
    <HintPath>$(RimWorldDir)\RimWorldWin64_Data\Managed\Assembly-CSharp.dll</HintPath>
    <Private>False</Private>
  </Reference>
  <Reference Include="UnityEngine">
    <HintPath>$(RimWorldDir)\RimWorldWin64_Data\Managed\UnityEngine.dll</HintPath>
    <Private>False</Private>
  </Reference>
  <Reference Include="UnityEngine.CoreModule">
    <HintPath>$(RimWorldDir)\RimWorldWin64_Data\Managed\UnityEngine.CoreModule.dll</HintPath>
    <Private>False</Private>
  </Reference>
  <Reference Include="0Harmony">
    <HintPath>..\packages\Lib.Harmony.2.3.3\lib\net48\0Harmony.dll</HintPath>
    <Private>True</Private>
  </Reference>
  <Reference Include="HugsLib">
    <HintPath>$(RimWorldDir)\Mods\HugsLib\Assemblies\HugsLib.dll</HintPath>
    <Private>False</Private>
  </Reference>
</ItemGroup>
```

### 3.3 Install NuGet Packages

```bash
# From project directory
nuget restore

# Or in Visual Studio:
# Tools → NuGet Package Manager → Restore NuGet Packages
```

**Required Packages:**
- `Lib.Harmony` (v2.3.3)
- `Krafs.Publicizer` (for accessing private RimWorld members)

---

## 4. Build Configuration

### 4.1 Build Profiles

**Debug Profile:**
```xml
<PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Debug|AnyCPU' ">
  <DebugSymbols>true</DebugSymbols>
  <DebugType>full</DebugType>
  <Optimize>false</Optimize>
  <DefineConstants>DEBUG;TRACE</DefineConstants>
</PropertyGroup>
```

**Release Profile:**
```xml
<PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Release|AnyCPU' ">
  <DebugType>pdbonly</DebugType>
  <Optimize>true</Optimize>
  <DefineConstants>TRACE</DefineConstants>
</PropertyGroup>
```

### 4.2 Post-Build Events

**Automatic Deployment to Mods Folder:**

```xml
<Target Name="PostBuild" AfterTargets="PostBuildEvent">
  <PropertyGroup>
    <ModDeployPath>$(RimWorldDir)\Mods\Law and Order</ModDeployPath>
  </PropertyGroup>

  <!-- Create mod directory -->
  <MakeDir Directories="$(ModDeployPath)" />

  <!-- Copy DLL -->
  <Copy SourceFiles="$(TargetPath)" DestinationFolder="$(ModDeployPath)\Assemblies\" />

  <!-- Copy Defs -->
  <ItemGroup>
    <DefFiles Include="$(ProjectDir)Defs\**\*.*" />
  </ItemGroup>
  <Copy SourceFiles="@(DefFiles)" DestinationFolder="$(ModDeployPath)\Defs\%(RecursiveDir)" />

  <!-- Copy Languages -->
  <ItemGroup>
    <LanguageFiles Include="$(ProjectDir)Languages\**\*.*" />
  </ItemGroup>
  <Copy SourceFiles="@(LanguageFiles)" DestinationFolder="$(ModDeployPath)\Languages\%(RecursiveDir)" />

  <!-- Copy About -->
  <ItemGroup>
    <AboutFiles Include="$(ProjectDir)About\**\*.*" />
  </ItemGroup>
  <Copy SourceFiles="@(AboutFiles)" DestinationFolder="$(ModDeployPath)\About\%(RecursiveDir)" />
</Target>
```

---

## 5. Required Dependencies

### 5.1 Install HugsLib

**Steam Workshop:**
1. Subscribe to HugsLib: https://steamcommunity.com/sharedfiles/filedetails/?id=818773962
2. Launch RimWorld once to download

**Manual Installation:**
1. Download from GitHub: https://github.com/UnlimitedHugs/RimworldHugsLib/releases
2. Extract to `RimWorld/Mods/HugsLib/`

**Verify:**
```
RimWorld/Mods/HugsLib/
├── About/
├── Assemblies/
│   └── HugsLib.dll
└── ...
```

### 5.2 Install Real Fog of War

**Steam Workshop:**
1. Subscribe: https://steamcommunity.com/sharedfiles/filedetails/?id=2899397064
2. Launch RimWorld once to download

**Verify:**
```
RimWorld/Mods/Real Fog of War/
├── About/
├── Assemblies/
│   └── [RealFoW].dll
└── ...
```

---

## 6. First Build

### 6.1 Build in Visual Studio

1. Open `Law and Order.sln`
2. Select **Debug** configuration
3. Build → Build Solution (Ctrl+Shift+B)
4. Check Output window for errors

**Expected Output:**
```
========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
```

### 6.2 Verify Deployment

Check deployed files:
```
RimWorld/Mods/Law and Order/
├── About/
│   ├── About.xml
│   └── Preview.png
├── Assemblies/
│   └── LawAndOrder.dll
├── Defs/
│   ├── CrimeTypeDefs/
│   ├── PunishmentDefs/
│   └── ...
└── Languages/
    └── English/
        └── Keyed/
            └── LawAndOrder_Keys.xml
```

---

## 7. Testing Setup

### 7.1 Launch RimWorld

**Enable Dev Mode:**
1. Launch RimWorld
2. Options → Enable development mode
3. Restart RimWorld

**Verify Mod Loaded:**
1. Main Menu → Mods
2. Find "Law and Order" in list
3. Check for errors in console (~/`)

### 7.2 Create Test Scenario

**Location:** `RimWorld/Mods/Law and Order/Defs/ScenarioDefs/Scenario_LawAndOrder_Test.xml`

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
  <ScenarioDef>
    <defName>LAO_TestScenario</defName>
    <label>Law and Order Test</label>
    <description>Test scenario for Law and Order mod.</description>
    <scenario>
      <summary>Quick test setup for Law and Order development.</summary>
      <playerFaction>
        <def>PlayerFaction</def>
        <factionDef>PlayerColony</factionDef>
      </playerFaction>
      <parts>
        <!-- 5 colonists with varied skills -->
        <li Class="ScenPart_ConfigPage_ConfigureStartingPawns">
          <def>ConfigPage_ConfigureStartingPawns</def>
          <pawnCount>5</pawnCount>
        </li>
        <!-- Start with resources -->
        <li Class="ScenPart_StartingThing_Defined">
          <def>StartingThing_Defined</def>
          <thingDef>Silver</thingDef>
          <count>5000</count>
        </li>
        <!-- Include raider for testing -->
        <li Class="ScenPart_ForcedIncident">
          <def>ForcedIncident</def>
          <incident>RaidEnemy</incident>
          <intervalDays>1</intervalDays>
        </li>
      </parts>
    </scenario>
  </ScenarioDef>
</Defs>
```

### 7.3 Enable Logging

**Create ModLog Helper:**

```csharp
// Utils/ModLog.cs
public static class ModLog
{
    private const string PREFIX = "[LawAndOrder] ";

    public static void Message(string msg)
    {
        Log.Message(PREFIX + msg);
    }

    public static void Warning(string msg)
    {
        Log.Warning(PREFIX + msg);
    }

    public static void Error(string msg)
    {
        Log.Error(PREFIX + msg);
    }
}
```

**Check Logs:**
- Windows: `%USERPROFILE%\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Player.log`
- Press `~` in-game for console

---

## 8. Debugging Setup

### 8.1 Attach Debugger

**Method 1: Attach to Process**

1. Build with **Debug** configuration
2. Launch RimWorld
3. Visual Studio → Debug → Attach to Process
4. Select `RimWorldWin64.exe`
5. Set breakpoints in code
6. Trigger breakpoint in-game

**Method 2: Launch with Debugger**

1. Project Properties → Debug
2. Start external program: `C:\Program Files (x86)\Steam\steamapps\common\RimWorld\RimWorldWin64.exe`
3. Press F5 to start debugging

### 8.2 Debugging Tips

**Breakpoint Best Practices:**
- Set breakpoints in `OnCrimeCommitted()`
- Set breakpoints in Harmony patches
- Use conditional breakpoints for specific pawns

**Watch Expressions:**
```csharp
// Useful watch expressions
pawn.LabelShort
crime.crimeType
crime.state
witnesses.Count
Find.TickManager.TicksGame
```

**Immediate Window Tricks:**
```csharp
// Execute code during debug
pawn.GetCrimeRecord().GetVisibleCrimes().Count

// Inspect collections
crime.witnesses.Select(w => w.LabelShort).ToList()

// Force state changes
crime.TransitionToConvicted(punishment)
```

---

## 9. Common Build Issues

### 9.1 "Assembly-CSharp.dll not found"

**Problem:** RimWorld path incorrect

**Solution:**
1. Verify `RIMWORLD_DIR` environment variable
2. Or edit `.csproj` with correct path
3. Restart Visual Studio

### 9.2 "HugsLib.dll not found"

**Problem:** HugsLib not installed

**Solution:**
1. Subscribe to HugsLib on Steam Workshop
2. Launch RimWorld once
3. Rebuild project

### 9.3 "Could not load file or assembly '0Harmony'"

**Problem:** Harmony version mismatch

**Solution:**
1. Check NuGet packages
2. Update to Harmony 2.3.3
3. Rebuild

### 9.4 "Access denied" when deploying

**Problem:** RimWorld is running with mod loaded

**Solution:**
1. Close RimWorld
2. Delete `RimWorld/Mods/Law and Order/Assemblies/*.dll`
3. Rebuild

### 9.5 Mod doesn't appear in mod list

**Problem:** About.xml incorrect or missing

**Solution:**
1. Verify `About/About.xml` exists
2. Check XML syntax
3. Verify `<packageId>` is unique

---

## 10. Development Workflow

### 10.1 Standard Workflow

```
1. Edit code in Visual Studio
2. Build (Ctrl+Shift+B)
3. Switch to RimWorld
4. Load game (or reload via Mod Reloading)
5. Test changes
6. Check logs for errors
7. Repeat
```

### 10.2 Hot Reload (Advanced)

**Install Mod Manager mod for hot reloading:**
- Allows reloading C# code without restarting
- Some limitations (can't reload Harmony patches)

**Or use RimWorld Development Tools:**
1. Enable Dev Mode
2. Use "Reload Defs" for XML changes
3. Full restart for C# changes

### 10.3 Version Control Workflow

```bash
# Create feature branch
git checkout -b feature/new-crime-type

# Make changes...
# Build and test...

# Commit changes
git add .
git commit -m "Add new crime type: vandalism"

# Push to remote
git push origin feature/new-crime-type

# Create pull request on GitHub
```

---

## 11. IDE Configuration

### 11.1 Visual Studio Extensions

**Recommended:**
- **ReSharper** (optional, paid): Code analysis and refactoring
- **CodeMaid**: Code cleanup
- **Productivity Power Tools**: Quality of life improvements

### 11.2 Code Style Settings

**File:** `.editorconfig` (place in repository root)

```ini
# EditorConfig for RimWorld mods

root = true

[*.cs]
indent_style = space
indent_size = 4
end_of_line = crlf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

# Naming conventions
dotnet_naming_rule.private_fields_with_underscore.severity = warning
dotnet_naming_rule.private_fields_with_underscore.symbols = private_fields
dotnet_naming_rule.private_fields_with_underscore.style = prefix_underscore

dotnet_naming_symbols.private_fields.applicable_kinds = field
dotnet_naming_symbols.private_fields.applicable_accessibilities = private

dotnet_naming_style.prefix_underscore.capitalization = camel_case
dotnet_naming_style.prefix_underscore.required_prefix = _

[*.xml]
indent_size = 2
```

### 11.3 Snippet Library

**Create code snippets for common patterns:**

**File:** `MySnippets/RecordCrime.snippet`

```xml
<?xml version="1.0" encoding="utf-8"?>
<CodeSnippets>
  <CodeSnippet Format="1.0.0">
    <Header>
      <Title>Record Crime</Title>
      <Shortcut>recordcrime</Shortcut>
    </Header>
    <Snippet>
      <Code Language="csharp">
        <![CDATA[CrimeUtils.RecordCrime(
    perpetrator: $perpetrator$,
    crimeType: CrimeType.$type$,
    location: $location$,
    map: $map$,
    victim: $victim$
);]]>
      </Code>
    </Snippet>
  </CodeSnippet>
</CodeSnippets>
```

---

## 12. Performance Profiling

### 12.1 RimWorld Profiler

**Enable in-game profiler:**
1. Dev Mode → Debug → Performance Profiler
2. Check "Law and Order" methods
3. Identify bottlenecks

### 12.2 Visual Studio Profiler

1. Debug → Performance Profiler
2. Select CPU Usage
3. Start profiling
4. Perform in-game actions
5. Stop profiling
6. Analyze results

---

## 13. Documentation Setup

### 13.1 XML Documentation

**Enable in Visual Studio:**
1. Project Properties → Build
2. Check "XML documentation file"
3. Set path: `bin\$(Configuration)\LawAndOrder.xml`

**Document all public members:**
```csharp
/// <summary>
/// Records a crime with automatic witness detection.
/// </summary>
/// <param name="perpetrator">The pawn who committed the crime</param>
/// <param name="crimeType">Type of crime committed</param>
/// <returns>The created crime instance</returns>
public static Crime RecordCrime(Pawn perpetrator, CrimeType crimeType)
{
    // ...
}
```

### 13.2 Generate Documentation

**Use DocFX or similar:**
```bash
docfx metadata
docfx build
```

---

## 14. Testing Tools

### 14.1 Dev Mode Tools

**In-game testing commands:**
- `T` - Open debug actions menu
- Create custom debug actions in `Source/Debug/DebugActions.cs`

**Example:**
```csharp
[DebugAction("Law and Order", "Record test crime", false, false, false, 0, false,
    actionType = DebugActionType.ToolMapForPawns, allowedGameStates = AllowedGameStates.PlayingOnMap)]
private static void RecordTestCrime(Pawn p)
{
    CrimeUtils.RecordCrime(p, CrimeType.Assault, p.Position, p.Map);
    Messages.Message($"Recorded test crime for {p.LabelShort}", MessageTypeDefOf.NeutralEvent);
}
```

### 14.2 Unit Testing (Optional)

**Install NUnit:**
```bash
Install-Package NUnit
Install-Package NUnit3TestAdapter
```

**Create test project:**
```
Law-and-Order.Tests/
├── CrimeUtilsTests.cs
├── EvidenceCalculationTests.cs
└── packages.config
```

---

## 15. Continuous Integration (Optional)

### 15.1 GitHub Actions

**File:** `.github/workflows/build.yml`

```yaml
name: Build

on: [push, pull_request]

jobs:
  build:
    runs-on: windows-latest

    steps:
    - uses: actions/checkout@v2

    - name: Setup .NET
      uses: actions/setup-dotnet@v1
      with:
        dotnet-version: '4.8'

    - name: Restore dependencies
      run: nuget restore

    - name: Build
      run: msbuild /p:Configuration=Release

    - name: Upload artifact
      uses: actions/upload-artifact@v2
      with:
        name: LawAndOrder-DLL
        path: bin/Release/LawAndOrder.dll
```

---

## 16. Troubleshooting

### Common Issues and Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Build succeeds but mod doesn't load | Missing About.xml | Check About/ folder |
| Harmony patches not working | Incorrect patch syntax | Check HarmonyPatch attribute |
| Crashes on load | Missing DLL reference | Verify all references copied |
| Changes not reflected | Old DLL cached | Delete deployed DLL, rebuild |
| Debugger won't attach | Multiple RimWorld processes | Close all, restart one |

---

## 17. Next Steps

After setup is complete:

1. ✅ Build project successfully
2. ✅ Verify mod loads in RimWorld
3. ✅ Create test save game
4. ✅ Review `Code-Patterns.md` for coding guidelines
5. ✅ Read `Architecture-Overview.md` for system design
6. ✅ Check `Contributing-Guide.md` for contribution workflow

---

**Setup Complete!** You're ready to develop Law and Order.

**Need Help?**
- Check `Troubleshooting` section above
- Review existing code in `/Source`
- Consult RimWorld modding documentation
- Ask questions in project discussions
