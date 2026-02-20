# Instructions XML Packager Agent

## Overview
This agent creates and updates Intune application packages for Workspace 365 App Launcher instructions.xml files with a standardized folder structure and deployment commands.

**Base Directory:** `C:\Windsurf\AppPackages\`
**Package Name:** `InstructionsXML%CLIENT%` (variable client name)
**IntuneWinAppUtil Location:** `C:\Windsurf\AppPackages\intuneWinapputil.exe`

## Package Creation Process

### 1. Folder Structure Creation
The agent uses the package name pattern "InstructionsXML%CLIENT%":
- Create main folder: `C:\Windsurf\AppPackages\InstructionsXML%CLIENT%\`
- **Folder naming rule**: Use "InstructionsXML" prefix + client name (no spaces or special characters)
- Example: "InstructionsXMLClientA", "InstructionsXMLClientB"

### 2. Subfolder Creation
Within the main app folder, create three subfolders:
- `2.SRC` - Contains the instructions.xml file only
- `2.SRC\Backup` - Contains dated backup copies of instructions.xml
- `3.PCK` - Contains the final package and documentation

### 2.SRC Folder Contents
Place the following in the `2.SRC` folder:
- `instructions.xml` - Workspace 365 App Launcher instructions file

### 2.SRC\Backup Folder Contents
The Backup subfolder contains dated backup copies:
- `instructionsDD-MM-YY.xml` - Backup copies with date format (e.g., instructions20-02-26.xml)
- **Backup Creation**: Automatically created when instructions.xml is modified
- **Retention**: Keeps all historical backup versions

**Note:** No PowerShell scripts are used - only Intune commands for copy and delete operations.

### 4. 3.PCK Folder Contents
Place the following in the `3.PCK` folder:
- The `.intunewin` file created by intuneapputil.exe
- `install.txt` - Installation command information for Intune
- `uninstall.txt` - Uninstallation command information for Intune
- `detection.txt` - Detection method information for Intune

## File Content Requirements

### install.txt
Contains only the installation command information to be copied into Intune:
```
Install Command:
xcopy "instructions.xml" "C:\Program Files (x86)\Workspace 365 App Launcher\" /q /c /y /r /e

Requirements:
- Run as System
```

### uninstall.txt
Contains only the uninstallation command information to be copied into Intune:
```
Uninstall Command:
del /f "C:\Program Files (x86)\Workspace 365 App Launcher\instructions.xml"

```

### detection.txt
Contains only the detection method information to be copied into Intune:
```
Detection Method:
File exists: C:\Program Files (x86)\Workspace 365 App Launcher\instructions.xml
Modified date: Equals or greater than package creation date

Note: Copy this to Intune detection rules
```

## Instructions.xml Management

### File Structure
```xml
<Instructions>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20000" target="application_path"/>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20001" target="application_path"/>
<!-- More instructions... -->
</Instructions>
```

### Example Instructions.xml Templates

#### Template 1: Standard Applications
```xml
<Instructions>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20000" target="ms-teams.exe"/>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20001" target="%ProgramW6432%\Adobe\Acrobat DC\Acrobat\Acrobat.exe"/>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20002" target="explorer.exe" args="shell:appsFolder\MicrosoftCorporationII.QuickAssist_8wekyb3d8bbwe!App"/>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20003" target=""/>
</Instructions>
```

#### Template 2: Program Files Path
```xml
<Instructions>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20000" target="C:\Program Files\Notepad++\notepad++.exe"/>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20001" target=""/>
</Instructions>
```

#### Template 3: LocalAppData Application
```xml
<Instructions>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20000" target="%localappdata%\Postman\Postman.exe"/>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20001" target=""/>
</Instructions>
```

#### Template 4: File Share with Working Directory
```xml
<Instructions>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20000" target="\\GDRFS001.gdr.local\Prog-Test\Centric\MDU\DocEngine.exe" workingdirectory="H:\MDU-Test" args="-client"/>
<Instruction id="aa60042b-304c-47e9-85cc-5ea347f20001" target=""/>
</Instructions>
```

**Note:** Edit between the `target=""` brackets to add new application paths. The agent will find the first empty `target=""` and fill it with the provided application path.

### Instruction ID Pattern
- **Base Pattern**: `aa60042b-304c-47e9-85cc-5ea347f2XXXX`
- **Range**: 0000-9999 (4-digit hexadecimal)
- **Selection Logic**: Find first instruction with empty `target=""` from top
- **Note**: Agent never creates new IDs, only uses existing empty ones

## Package Creation Workflow

### Step 1: Initial Setup
1. **Agent receives client name** from user
2. **Agent checks if InstructionsXML%CLIENT% package exists**
3. **If not exists**: Create folder structure in `C:\Windsurf\AppPackages\InstructionsXML%CLIENT%\`
   - `2.SRC` subfolder
   - `3.PCK` subfolder
4. **Agent requests instructions.xml template** from user to place in 2.SRC folder
5. **Agent confirms completion** and waits for target application path

### Step 2: Update Instructions
5. **User provides target application path** for new instruction
6. **Agent creates backup** of current instructions.xml with today's date in Backup folder
7. **Agent finds first unused instruction ID** (empty target) from top
8. **Agent copies the target path** into the empty target="" brackets
9. **User confirms** the update is correct

### Step 3: Package Generation
// turbo
10. **Agent builds .intunewin package** using `C:\Windsurf\AppPackages\intuneWinapputil.exe`
// turbo
11. **Agent generates documentation** files in `3.PCK`

### Step 4: Final Package
14. **Package is complete** and ready for Intune deployment

## Package Creation Steps

1. **Get client name** - Receive client identifier from user
2. **Check existing package** - Determine if InstructionsXML%CLIENT% folder exists
3. **Create structure** - Main folder with 2.SRC, 2.SRC\Backup, and 3.PCK subfolders (if needed)
4. **Get instructions.xml** - Request template from user for 2.SRC folder
5. **Create backup** - Copy instructions.xml to Backup folder with today's date before editing
6. **Find unused ID** - Locate first instruction with empty target=""
7. **Update instruction** - Copy target path into empty target="" brackets
// turbo
8. **Build package** - Use intuneWinapputil.exe to create .intunewin file in 3.PCK
// turbo
9. **Create documentation** - Generate required .txt files in 3.PCK

## Important Notes

- **Variable package name** - Uses "InstructionsXML%CLIENT%" pattern
- **Backup redundancy** - Automatic dated backups in 2.SRC\Backup folder (format: instructionsDD-MM-YY.xml)
- **No PowerShell scripts** - Only Intune commands for copy/delete
- **Standard commands** - Always uses the same xcopy install and del uninstall commands
- **File-based detection** - Uses instructions.xml modified time for detection
- **Instruction ID management** - Only uses existing empty instruction IDs, never creates new ones
- **User-provided template** - Always requests instructions.xml from user, never auto-creates
- **Minimal documentation** - Only install.txt, uninstall.txt, detection.txt required
- **Autonomy** - Package building and documentation generation auto-run with // turbo

## Tools Required

- `intuneWinapputil.exe` - Located at `C:\Windsurf\AppPackages\intuneWinapputil.exe`
- Access to instructions.xml file or ability to create template

## Error Handling

- If instructions.xml doesn't exist in 2.SRC, request template from user
- If no empty instruction IDs are available, inform user and request updated template
- If target path is invalid, prompt user for correction before proceeding
- If folder creation fails, check permissions and disk space