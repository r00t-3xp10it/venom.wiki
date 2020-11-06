### :octocat: SYNOPSIS:

**cmdlet to read/browse/download files from compromised target machine (windows).**

   Author: r00t-3xp10it (SSA RedTeam @2020)<br />
   Tested Under: Windows 10 - Build 18363<br />
   Required Dependencies: python (http.server)<br />
   Optional Dependencies: curl|Start-BitsTransfer<br />
   PS cmdlet Dev version: v1.5<br />

<br />

### :octocat: The reason why:

   venom amsi evasion agents are reverse tcp shell's written in diferent languages (**ps|python|exe**).<br />
   Thats meens attacker gets back a **cmd** prompt to interact with remote system. A fews days ago in a github<br />
   conversation **`@europol123`** have ask me how do i download files from compromissed machine using shell access ?<br /><br />
   **My response:** Use python http.server executed on target machine to build an webserver, and then access it on<br />
   attacker web browser to be abble to read/download/browse directorys. **<= REMARK:** http.server its limmited to<br />
   what he can do derivated to directory ACL permissions (F)(R)(W) attributes ..<br /><br />
   **His response:** And if target machine does not have python (http.server) installed ??<br /><br />
   **My response:** Use Social Engineering technic to trick target user into installing python..<br />
   And thats the main reason why **[`webserver.ps1`](https://github.com/r00t-3xp10it/venom/blob/master/aux/webserver.ps1)** have born ...
