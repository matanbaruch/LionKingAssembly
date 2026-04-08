# Building Lion King Assembly - Complete Guide

This guide provides step-by-step instructions for compiling and running the Lion King Assembly game from source code.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Quick Start](#quick-start)
3. [Detailed Build Instructions](#detailed-build-instructions)
4. [Troubleshooting](#troubleshooting)
5. [Development Setup](#development-setup)

## Prerequisites

### Required Software

#### For Running (Choose One)
- **DOSBox** - DOS emulator for modern systems
  - Linux: `sudo apt install dosbox`
  - macOS: `brew install dosbox`
  - Windows: Download from [dosbox.com](https://www.dosbox.com)

#### For Building from Source
- **TASM** (Turbo Assembler) 5.0+ or
- **MASM** (Microsoft Macro Assembler) 6.0+
- **DOSBox** (for running the assembler if on modern OS)

### File Requirements
- `simba.asm` - Main game source code
- `1.PCX` - Menu background image
- `AFTER.PCX` - Game background image
- `help.pcx` - Help screen image

## Quick Start

### Option 1: Run Pre-compiled Executable
```bash
# Navigate to game directory
cd LionKingAssembly

# Run the game
dosbox SIMBA.EXE
```

### Option 2: Build and Run
```bash
# In DOSBox or DOS environment
TASM /m simba.asm
TLINK /t simba.obj
SIMBA.EXE
```

## Detailed Build Instructions

### Method 1: Using DOSBox (Recommended for Modern Systems)

#### Step 1: Install DOSBox
```bash
# Linux (Ubuntu/Debian)
sudo apt update
sudo apt install dosbox

# macOS
brew install dosbox

# Arch Linux
sudo pacman -S dosbox
```

#### Step 2: Prepare Assembly Tools

Download and extract Turbo Assembler in a directory accessible to DOSBox.

#### Step 3: Mount Directories in DOSBox
```bash
# Start DOSBox
dosbox

# Inside DOSBox, mount your directories
mount c /path/to/LionKingAssembly
mount d /path/to/turbo/assembler

# Change to game directory
c:
cd \code

# Add assembler to path
set PATH=D:\;%PATH%
```

#### Step 4: Assemble the Code
```bash
# Assemble with TASM
TASM /m simba.asm

# This creates simba.obj
```

#### Step 5: Link the Object File
```bash
# Link to create executable
TLINK /t simba.obj

# This creates simba.exe
```

#### Step 6: Copy to Root and Run
```bash
# Copy executable to root
copy simba.exe ..

# Move to root
cd ..

# Run the game
SIMBA.EXE
```

### Method 2: Using MASM

```bash
# Assemble
MASM simba.asm;

# Link
LINK simba.obj;

# Run
SIMBA.EXE
```

### Method 3: Real DOS System

If you're fortunate enough to have a real DOS system or DOS partition:

```bash
# Copy all files to DOS
# Navigate to directory
cd \LIONKING

# Assemble
TASM /m simba.asm

# Link
TLINK /t simba.obj

# Run
SIMBA.EXE
```

## Detailed Assembly Options

### TASM Command Line Options

```bash
TASM [options] source [,object] [,listing] [,cross-ref]
```

**Useful Options:**
- `/m` - Enable multiple passes (required for this code)
- `/ml` - Case-sensitive labels
- `/mx` - Case-sensitive symbols
- `/w2` - Warning level 2
- `/z` - Display source lines with errors
- `/l` - Generate listing file

**Example with all options:**
```bash
TASM /m /w2 /z simba.asm, simba.obj, simba.lst
```

### TLINK Command Line Options

```bash
TLINK [options] objfiles [,exefile] [,mapfile] [,libraries]
```

**Useful Options:**
- `/t` - Create .COM executable (tiny model)
- `/v` - Include debug information
- `/m` - Create map file
- `/s` - Detailed segment map

**Example with options:**
```bash
TLINK /t /m simba.obj, simba.exe, simba.map
```

## Assembler Selection Guide

### TASM vs MASM

| Feature | TASM | MASM |
|---------|------|------|
| **Syntax** | Ideal syntax support | Compatible |
| **Speed** | Faster | Slower |
| **Ideal Models** | All models | All models |
| **Directives** | Extended | Standard |
| **Our Recommendation** | ✅ Preferred | ✅ Compatible |

### Syntax Compatibility

The code is written to be compatible with both assemblers:
```assembly
Model Small    ; Works in both
.386          ; Works in both
ASSUME        ; Works in both
```

## Troubleshooting

### Common Errors and Solutions

#### Error: "Out of memory"
**Problem:** Insufficient DOS memory
**Solution:**
```bash
# In DOSBox config, increase memory
[dosbox]
memsize=16
```

#### Error: "Illegal instruction"
**Problem:** Using 386 instructions on 8086 system
**Solution:** Remove or comment out `.386` directive for older CPUs

#### Error: "Undefined symbol: PicXsize"
**Problem:** Multiple pass issue
**Solution:** Ensure `/m` flag is used: `TASM /m simba.asm`

#### Error: "Cannot open file: AFTER.PCX"
**Problem:** Missing PCX files
**Solution:** Ensure all .PCX files are in the same directory as .EXE

#### Error: "Stack overflow"
**Problem:** Recursive call or infinite loop
**Solution:** Check recent code changes, restore from backup

#### Warning: "Location counter overflow"
**Problem:** Segment exceeds 64KB
**Solution:** Use multiple segments or reduce code size

### Linker Errors

#### Error: "No stack segment"
**Problem:** Stack not defined
**Solution:** Code includes `Stack 100h` directive, verify it's present

#### Error: "Unresolved external"
**Problem:** Calling undefined procedure
**Solution:** Check all procedure names match their definitions

### Runtime Errors

#### Black Screen
**Problem:** Video mode not set or PCX files missing
**Solutions:**
1. Verify all .PCX files are present
2. Check video mode setting (Mode 13h)
3. Test with: `dosbox -conf dosbox.conf SIMBA.EXE`

#### No Sound
**Problem:** PC speaker not enabled in DOSBox
**Solution:** Add to dosbox.conf:
```ini
[speaker]
pcspeaker=true
pcrate=44100
```

#### Slow Performance
**Problem:** DOSBox cycles too low
**Solution:** Add to dosbox.conf:
```ini
[cpu]
cycles=10000
```

## Development Setup

### Recommended DOSBox Configuration

Create a `dosbox.conf` file:

```ini
[autoexec]
# Mount directories
mount c /path/to/LionKingAssembly
mount d /path/to/tasm
c:
set PATH=D:\;%PATH%

[cpu]
core=auto
cputype=auto
cycles=10000

[render]
scaler=normal2x
aspect=true

[speaker]
pcspeaker=true
pcrate=44100
tandy=off
disney=false

[dosbox]
memsize=16
```

### Build Script (DOS Batch File)

Create `BUILD.BAT`:
```batch
@echo off
echo Building Lion King Assembly Game...
echo.

echo Step 1: Assembling...
tasm /m /w2 /z code\simba.asm
if errorlevel 1 goto error

echo Step 2: Linking...
tlink /t code\simba.obj, SIMBA.EXE
if errorlevel 1 goto error

echo.
echo Build successful! Run SIMBA.EXE to play.
goto end

:error
echo.
echo Build failed! Check errors above.

:end
```

### Makefile (for GNU Make in DOSBox)

Create `Makefile`:
```makefile
# Lion King Assembly Makefile

ASM = tasm
LINK = tlink
ASMFLAGS = /m /w2
LINKFLAGS = /t

TARGET = SIMBA.EXE
SOURCE = code\simba.asm
OBJECT = code\simba.obj

all: $(TARGET)

$(TARGET): $(OBJECT)
	$(LINK) $(LINKFLAGS) $(OBJECT), $(TARGET)

$(OBJECT): $(SOURCE)
	$(ASM) $(ASMFLAGS) $(SOURCE)

clean:
	del $(OBJECT)
	del $(TARGET)

run: $(TARGET)
	$(TARGET)
```

## Building for Different Targets

### Tiny Model (.COM file)
```bash
# Already configured in source
# Creates ~100KB executable
TASM /m simba.asm
TLINK /t simba.obj
```

### Small Model (.EXE file)
```bash
# Change Model to Small
# Modify header: Model Small -> Model Small
TASM /m simba.asm
TLINK simba.obj
```

## File Size Information

| File | Size | Purpose |
|------|------|---------|
| simba.asm | ~90KB | Source code |
| simba.obj | ~15KB | Object file |
| SIMBA.EXE | ~100KB | Executable |
| 1.PCX | ~16KB | Menu background |
| AFTER.PCX | ~35KB | Game background |
| help.pcx | ~17KB | Help screen |

## Performance Optimization

### Compile-Time Optimizations

1. **Remove Debug Symbols**
```bash
TLINK /t simba.obj    # No /v flag
```

2. **Optimize for Size**
```bash
# Ensure procedures are used efficiently
# Remove unused code sections
```

3. **Optimize for Speed**
```bash
# Use registers instead of memory
# Minimize procedure calls in loops
```

### Assembly Best Practices

1. **Register Usage**
   - Keep frequently used values in registers
   - Use `pusha`/`popa` to preserve all registers

2. **Memory Access**
   - Group memory accesses together
   - Use direct addressing when possible

3. **Loop Optimization**
   - Unroll small loops
   - Use `dec`/`jnz` instead of `cmp`/`jne`

## Testing Your Build

### Verification Checklist

- [ ] Code assembles without errors
- [ ] Code links without warnings
- [ ] Executable runs in DOSBox
- [ ] Menu displays correctly
- [ ] Mouse navigation works
- [ ] Game starts from menu
- [ ] Controls respond properly
- [ ] Sound effects play (if speaker enabled)
- [ ] Graphics display correctly
- [ ] Game exits cleanly

### Test Commands

```bash
# Quick build and test
TASM /m simba.asm && TLINK /t simba.obj && SIMBA.EXE

# Build with maximum warnings
TASM /m /w2 /z simba.asm

# Create detailed map file
TLINK /t /m /s simba.obj
```

## Additional Resources

### Assembly Language Resources
- [x86 Assembly Guide](https://www.cs.virginia.edu/~evans/cs216/guides/x86.html)
- [TASM Manual](http://www.csee.umbc.edu/~chang/cs313.s02/turbo.html)
- [DOS Interrupts Reference](http://www.ctyme.com/intr/int.htm)

### DOSBox Resources
- [DOSBox Wiki](https://www.dosbox.com/wiki/)
- [DOSBox Configuration](https://www.dosbox.com/wiki/Dosbox.conf)

### Game Development
- [VGA Mode 13h Programming](https://en.wikipedia.org/wiki/Mode_13h)
- [PC Speaker Programming](http://www.osdever.net/tutorials/view/brans-kernel-development-tutorial)

## Support

### Getting Help

1. **Check the README.md** - Basic information
2. **Check ENHANCEMENTS.md** - Technical details
3. **Review this BUILD.md** - Compilation issues
4. **Check GitHub Issues** - Known problems

### Reporting Build Issues

When reporting issues, include:
- Assembler version (TASM/MASM)
- Operating system
- DOSBox version (if applicable)
- Full error message
- Steps to reproduce

---

**Happy Building!** 🦁👑

*For gameplay instructions, see README.md*
*For technical details, see ENHANCEMENTS.md*
