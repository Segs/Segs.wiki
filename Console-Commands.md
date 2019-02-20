## Summary
This page aims to be definitive, but as commands and features are added, this list may be incomplete. In the client, use /cmdlist to see a full list of all available commands.

### Notes
For any command with [value] listed, replace with the value you want. The brackets are not necessary (see examples).

### Admin
<table>
  <tr>
    <th>Command</th>
    <th>Description</th>
    <th>Example</th>
    <th>Access Level</th>
  </tr>
  <tr>
    <td>/dialog [string], /dlg [string]</td>
    <td>Opens a dialog box with the specific string.</td>
    <td>/dlg Hello World!</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/hasControlID</td>
    <td>Force the server to acknowledge input IDs (toggle).</td>
    <td>/hasControlID</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/fullUpdate</td>
    <td>Full update (toggle).</td>
    <td>/fullUpdate</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/infoMessage [value] [string], /imsg [value] [string]</td>
    <td>Sends an information message into chat (global). Value must be between 1 and 16 (inclusively) and changes the appearance of the message. The command will state 1 and 21, but 17-21 do not seem to have any effect.</td>
    <td>/imsg 1 Server restart in 5 minutes.</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/script [target]</td>
    <td>Runs the specified script.</td>
    <td>unknown</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/updateID [value]</td>
    <td>Update ID.</td>
    <td>/updateID 1</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/friendsDump, /friendsDebug</td>
    <td>Output friendlist info to console.</td>
    <td>/friendsDump</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/guiDump, /guiDebug</td>
    <td>Output GUI settings to console.</td>
    <td>/guiDump</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/keybindDump, /keybindDebug</td>
    <td>Output keybind settings to console.</td>
    <td>/keybindDump</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/toggleLogging [value], /log [value]</td>
    <td>Modify log categories (e.g. input, teams, etc.)</td>
    <td>unknown values accepted</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/teamDump, /teamDebug</td>
    <td>Output team settings to console.</td>
    <td>/teamDump</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/settingsDump, /settingsDebug</td>
    <td>Output settings.cfg to console.</td>
    <td>/settingsDump</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/inter</td>
    <td>Toggle interpolation (may cause crashes).</td>
    <td>/inter</td>
    <td>Admin(9)</th>
  </tr>
</table>

### Character
<table>
  <tr>
    <th>Command</th>
    <th>Description</th>
    <th>Example</th>
    <th>Access Level</th>
  </tr>
  <tr>
    <td>/addboost [name] [level]</td>
    <td>Gives you an enhancement of stated type and level. [level] is optional.</td>
    <td>/addboost generic_damage 5 /addboost mutation_accuracy</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/setDebt [value]</td>
    <td>Sets your Debt to the stated value.</td>
    <td>/setDebt 1000</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/setEnd [value]</td>
    <td>Sets your current (not max) Endurance to the stated value (can not go over max).</td>
    <td>/setEnd 100</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/setHP [value]</td>
    <td>Sets your current (not max) HP to the stated value. Can go over max, but may get reset upon taking damage.</td>
    <td>/setHP 100</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/setInf [value]</td>
    <td>Sets your Influence to the stated value.</td>
    <td>/setInf 10000</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/setCombatLevel [value]</td>
    <td>Sets your Combat Level to the stated value.</td>
    <td>/setCombatLevel 10</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/setLevel [value]</td>
    <td>Sets your level to the stated value. May not give all expected powers or capabilities.</td>
    <td>/setLevel 10</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/setXP [value]</td>
    <td>Sets your XP to the stated value.</td>
    <td>/setXP 1000</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/setCustomTitles "generic title" "origin title" "special title"</td>
    <td>Sets all three titles manually.</td>
    <td>/setCustomTitles "Styled" "Obscene" "Contest Winner"</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/setTitles, /title</td>
    <td>Opens the title selection window.</td>
    <td>/title</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/setSpecialTitle "special title"</td>
    <td>Sets your Special (third, yellow) title.</td>
    <td>/setSpecialTitle "Contest Winner"</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/respec</td>
    <td>Start respec.</td>
    <td>/respec</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/train</td>
    <td>Train up one level.</td>
    <td>/train</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/updateChar, /charUpdate, /save</td>
    <td>Updates character information in the database.</td>
    <td>/save</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/debugChar, /charDebug</td>
    <td>View your character's debug information.</td>
    <td>/debugChar</td>
    <td>Admin(9)</th>
  </tr>
</table>

### Movement
<table>
  <tr>
    <th>Command</th>
    <th>Description</th>
    <th>Example</th>
    <th>Access Level</th>
  </tr>
  <tr>
    <td>/fly, /flying</td>
    <td>Toggle flying on/off.</td>
    <td>/fly</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/falling</td>
    <td>Toggle falling on/off.</td>
    <td>/falling</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/sliding</td>
    <td>Toggle sliding on/off.</td>
    <td>/sliding</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/jumping</td>
    <td>Toggle jumping on/off.</td>
    <td>/jumping</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/stunned</td>
    <td>Toggle stunned character on/off.</td>
    <td>/stunned</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/jumppack</td>
    <td>Toggle jump pack on/off. (Appears buggy as of v0.6)</td>
    <td>/jumppack</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/setSpeed [value], /speed [value]</td>
    <td>Set your player speed (1 is default).</td>
    <td>/speed 5</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/setBackupSpd [value], /backupSpd [value]</td>
    <td>Set your player backup speed (1 is default and this value gets multiplied by player speed).</td>
    <td>/backupSpd 5</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/setJumpHeight [value], /jumpHeight [value]</td>
    <td>Set your player jump height (1 is default).</td>
    <td>/jumpHeight 10</td>
    <td>Admin(9)</th>
  </tr>
</table>

### Team
<table>
  <tr>
    <th>Command</th>
    <th>Description</th>
    <th>Example</th>
    <th>Access Level</th>
  </tr>
  <tr>
    <td>/kick [player], /k [player]</td>
    <td>Kick player from team.</td>
    <td>/k broxen</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/invite [player], /i [player]</td>
    <td>Invite player to team.</td>
    <td>/i kezlyr</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/leaveteam</td>
    <td>Leave the team you're currently on.</td>
    <td>/leaveteam</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/makeleader [player], /ml [player]</td>
    <td>Make another player team leader (only usable by current team leader).</td>
    <td>/ml mattes</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/findmember</td>
    <td>Open looking for group (lfg) window (UI?).</td>
    <td>/findmember</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/lfg</td>
    <td>Toggle looking for group (lfg) status.</td>
    <td>/lfg</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/setTeam [value], /setTeamID [value]</td>
    <td>Set the ID for your team.</td>
    <td>/setTeam 1</td>
    <td>Admin(9)</th>
  </tr>
</table>

### User Interface
