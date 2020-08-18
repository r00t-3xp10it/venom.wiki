<br />


**Module:** `venom (main menu) => Categorie nº8 (Amsi Evasion) => Agent nº5 (PDF Trojan)`<br /><br />

### Description
This Venom module will ask the attacker to insert a PDF document, create a C program that will be compiled with the help<br />
of GCC (mingw32) into a binary.exe where is main task its to download and run the attacker Legitimate PDF document and<br />
the Client.exe (reverse tcp shell) from attacker's apache2 webserver using PowerShell interpreter to execute commands.<br /><br />


### Social engineering
This Module has created to allow attacker's to deliver one binary.exe disguised as one PDF document. for this effect venom<br />
uses wine32 + ResourceHacker.exe to be abble to replace the binary.exe icon to conrrespond to one pdf document.<br /><br />

<br /><br />

### Module Dependencies
- GCC (mingw32)
- Wine (32bits)
  - ResourceHacker.exe


<br /><br />

### GCC Manual Install
**Description:** GCC (mingw32) its required for venom to be able to compile the dropper.c (template folder) into one binary.exe<br />

- **x86 (32bits) Architectures:** `sudo apt-get update && apt-get install mingw32 -y`
- **x64 (64bits) Architectures:** `sudo apt-get update && apt-get install mingw-w64 -y`

<br /><br />

### Wine (32its) Install

<br /><br />

### ResourceHacker Install

<br /><br />