# Onyx Multi-Module Linking Guide (.md)
To build Onyx with modular compilation while keeping runtime speeds blazing fast (<1ms>), you can compile modules independently and then link them together with an Onyx Linker Directive file (.oxyld).
## 1. Creating the Code Modules 

Let's build a library file that handles variables or algorithms:
```math_library.onyx
# Math Library
let multiplier = 5
let offset = 250
```
Let's build the main program that utilizes variables declared inside the imported libraries:
```main_program.onyx
# Main Logic File
let calculated_value = (multiplier * 4) + offset
print(calculated_value)
```
## 2. Writing the Linker Directive Script (project.oxyld)
Your linker file directs the static compiler to merge the compiled targets, resolving variable index scopes inside the global Constant Table of the VM:# Onyx Linker Directive Configuration
```onyx
# Statically links library targets together
LINK math_library.onyxb
LINK main_program.onyxb

OUTPUT executable.onyxb
```
## 3. How to Compile, Link, and Run Natively
Run these commands in your Windows/MinGW terminal:
```powershell
# 1. Transpile the Onyx C source code into AT&T Assembly
gcc -S -O2 -masm=att onyx.c -o onyx.asm

# 2. Assemble and link the intermediate Assembly code into the executable
gcc onyx.asm -o onyx.exe

# 3. Compile your Onyx modules independently using the compiled engine
onyx.exe compile math_library.onyx
onyx.exe compile main_program.onyx

# 4. Statically link everything into one binary via project.oxyld
onyx.exe link project.oxyld

# 5. Run the high-performance integrated executable target on the VM
onyx.exe run executable.onyxb
```
