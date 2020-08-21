<br />


### :octocat: Module:
`venom => Categorie nº8 (Amsi Evasion) => Agent nº5 (PDF Trojan)`<br /><br />

### :octocat: Description
This Venom module will ask the attacker to insert a PDF document, creates a [C program](https://gist.github.com/r00t-3xp10it/001fb01363e4b2b7ffab447cfe9090eb) that will be compiled with the help<br />
of [GCC (mingw32)](https://github.com/r00t-3xp10it/venom/wiki/Venom-Amsi-Evasion---agent-n%C2%BA5-(PDF-Trojan)#gcc-manual-install) into a binary.exe where is main task its to download and run the attacker Legitimate PDF document and<br />
the [Client.exe (reverse tcp shell)](https://github.com/r00t-3xp10it/venom/tree/master/bin/Client.exe) from attacker's apache2 webserver. Using for that the Remote-Host PowerShell interpreter.<br /><br />


### :octocat: Social engineering
This module was created to allow the attacker to deliver a binary.exe disguised as a PDF document. for this effect,<br />
venom uses wine32 + ResourceHacker.exe to be able to replace the binary.exe icon to match a pdf document icon.<br />
'For when the target executes the dropper..To download/run the pdf and to download/run the Client.exe (in background)'<br />

![rep](https://user-images.githubusercontent.com/23490060/90574975-3baf6480-e1b2-11ea-9722-d139595a45b6.png)<br /><br />

### :octocat: Module Dependencies
- [GCC => (mingw32 or mingw-w64)](https://gcc.gnu.org/)
- [Wine => (32bits Mandatory)](https://www.winehq.org/)
  - [wine-mono-4.9.4 => (Or latest version)](https://dl.winehq.org/wine/wine-mono/)
  - [ResourceHacker.exe => (32bits binary)](http://www.angusj.com/resourcehacker/)

<br />

### :octocat: Wiki Quick JumpLinks
**[1] - [GCC (mingw32 or mingw-w64) Manual Install](https://github.com/r00t-3xp10it/venom/wiki/Venom---Amsi-Evasion---agent-n%C2%BA5-(PDF-Trojan)#-gcc-mingw32-or-mingw-w64-manual-install)**<br />
**[2] - [Wine (32bits) Install - Mandatory](https://github.com/r00t-3xp10it/venom/wiki/Venom---Amsi-Evasion---agent-n%C2%BA5-(PDF-Trojan)#-wine-32bits-install---mandatory)**<br />
**[3] - [ResourceHacker Install (x86|x64)](https://github.com/r00t-3xp10it/venom/wiki/Venom---Amsi-Evasion---agent-n%C2%BA5-(PDF-Trojan)#-resourcehacker-install-x86x64)**<br />
**[4] - [Credits Special Thanks](https://github.com/r00t-3xp10it/venom/wiki/Venom---Amsi-Evasion---agent-n%C2%BA5-(PDF-Trojan)#-credits--special-thanks-)**<br />
**[5] - [Report Issues](https://github.com/r00t-3xp10it/venom/issues)**<br /><br />

---

### :octocat: Module screenshots

<br />

![pdf1](https://user-images.githubusercontent.com/23490060/90577728-897b9b00-e1b9-11ea-925f-1662e86c54c5.png)<br />
![pdf2](https://user-images.githubusercontent.com/23490060/90577763-99937a80-e1b9-11ea-92e8-2758221c388c.png)<br />
![pdf3](https://user-images.githubusercontent.com/23490060/90578479-52a68480-e1bb-11ea-9d5e-1e8070060f8e.png)<br />
![ban](https://user-images.githubusercontent.com/23490060/90834542-6af4db80-e342-11ea-906d-c4e45ed7e6f7.png)<br />
**Remark:** Venom does **not** stop the Client.exe (process) on target-Host, we need to do it manually ..<br />
**Remark:** I have named the Client description field to: `Cumulative Security Update KB4524147 (client)` for easy find.<br />
![taskman](https://user-images.githubusercontent.com/23490060/90702638-a11f5600-e283-11ea-9fc1-ed8cfe121a06.png)<br /><br />

---

<br />

### 📦 GCC (mingw32 or mingw-w64) Manual Install
**Description:** GCC (mingw32 or mingw-w64) its required for venom to be able to compile the dropper.c into one binary.exe<br />
**Remark:** Chose the rigth command based on your system architecture in use (x86 OR x64) OR based on venom settings file<br />
**Remark:** Further information about this topic can be found **[`here`](https://cyberdef.wordpress.com/2020/02/08/cant-download-mingw32-on-kali-4-17/)**<br />

**x86 (32bits) Architectures:**
- Install mingw32
```
sudo apt-get update && apt-get install mingw32 -y
```

<br /><br />

**x64 (64bits) Architectures:**
- Install mingw-W64
  - **Remark:** Remmenber that if target OS its x86 (32bits) the dropper.exe<br />
    will not execute if compiled with x64 mingw-W64 library (non compatible arch)
```
sudo apt-get update && apt-get install mingw-w64 -y
```

- **[jump-to-top](https://github.com/r00t-3xp10it/venom/wiki/Venom---Amsi-Evasion---agent-n%C2%BA5-(PDF-Trojan)#octocat-module)**
---

<br /><br />

### 📦 Wine (32bits) Install - Mandatory
**Description:** Wine (32bits) its required for venom to be able to execute the Server.exe thats going to recive the tcp connection<br />
**Remark:** venom requires the use of **wine (32bits)** because the Server/Client are x86 architecture compiled binarys<br />
**Remark:** Remmenber that **ResourceHacker.exe** provided by venom its an x86 (32bits) binary. So... requires wine32<br /><br />

**x86 (32bits) Architectures:**
- Install Wine
```
  sudo apt-get update && apt-get install wine
  winecfg
```

- Install wine-mono
```
  cd venom/bin
  wine msiexec /i wine-mono-4.9.4.msi
```

<br /><br />

**x64 (64bits) Architectures:**
- Install Wine
```
  sudo apt-get update && apt-get install wine
  winecfg
```

- install wine32 in x64 architectures systems
```
  sudo dpkg --add-architecture i386
  sudo apt-get update
  sudo apt-get -y dist-upgrade --allow-downgrades
  sudo apt-get install -y wine wine32:i386 wine64 libwine libwine:i386 fonts-wine winbind winetricks
```

<br />

- Config wine to use 32bits applications

|syntax|description|
|---|---|
|WINEARCH=win32|Wine will start a 64-bit environment by default. You can change this behavior (to 32-bit)<br />using the **WINEARCH** environment variable. You can combine this with **WINEPREFIX** to<br />make a separate win32 and win64 environment ( wine multi-arch supoort )|
|WINEPREFIX=/root/.wine|By default, Wine stores its config files and installed Windows programs in **`/root/`.wine**<br />under Kali linux distributions. But You can override the location Wine uses for a prefix with<br />the **WINEPREFIX** environment variable. ( if you wish to install it on a diferent location. )|

```
  sudo mkdir -p /run/user/0/
  sudo WINEARCH=win32 WINEPREFIX=/root/.wine32 winecfg

  cd venom/bin
  wine msiexec /i wine-mono-4.9.4.msi
```

<br /><br />

---

**How to revert wine32 (32bits) to use x64 architecture again** ❓
  - **Remark:** In x64 architectures Venom framework will auto-revert **`wine32`** arch settings used by this module to work<br />
  to previous state (system default) after have finished is job (**`revert wine32 => wine64`**) using the follow command:
```
  sudo WINEARCH=win64 WINEPREFIX=/root/.wine winecfg
```

**Remark:** If you have **`wine`** installed in a diferent location ( **`/root/.wine`** = Kali default location) then venom users can still<br />
config a diferent location editing venom **`settings`** file that contains the **'wine absoluct path'** that this module requires<br />
![oki](https://user-images.githubusercontent.com/23490060/90844151-2aee2280-e35b-11ea-8a82-6be3ecf011aa.png)<br />

- **[jump-to-top](https://github.com/r00t-3xp10it/venom/wiki/Venom---Amsi-Evasion---agent-n%C2%BA5-(PDF-Trojan)#octocat-module)**
---

<br /><br />

### 📦 ResourceHacker Install (x86|x64)
**Description:** ResourceHacker.exe its required for venom to be able to replace the dropper.exe icon for one pdf icon.<br />
**Remark:** Install ResourceHacker under: wine **`Program Files`** folder .. do NOT install it on: **`Program Files (x86)`**<br />
**Remark:** RH venom default (x86) install: `/root/.wine/drive_c/Program Files/Resource Hacker/ResourceHacker.exe`<br />
**Remark:** RH venom default (x64) install: `/root/.wine32/drive_c/Program Files/Resource Hacker/ResourceHacker.exe`<br />

- Install ResourceHacker
```
  cd venom/bin
  wine reshacker_setup.exe
```

<br /><br />

- **[jump-to-top](https://github.com/r00t-3xp10it/venom/wiki/Venom---Amsi-Evasion---agent-n%C2%BA5-(PDF-Trojan)#octocat-module)**
---

<br />

### 🥇 Credits & Special Thanks 🎉

|Name|Job|
|---|---|
|@Shanty Damayanti (my geek wife)|for having 'commissioned' me this service (pdf trojan)|
|@codings9|[for helping me debug Server\Client execution on linux x64 system](https://gist.github.com/r00t-3xp10it/13e1bd5c657a1bd38bdf0a82d0e63309#gistcomment-3153563)|
|@An Ik|[for helping me debug venom.sh (agent nº5 module) on linux x64 systems](https://gist.github.com/r00t-3xp10it/001fb01363e4b2b7ffab447cfe9090eb)|

- **[jump-to-top](https://github.com/r00t-3xp10it/venom/wiki/Venom---Amsi-Evasion---agent-n%C2%BA5-(PDF-Trojan)#octocat-module)**

<br /><br />