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
    <td>/script</td>
    <td>Runs the specific script.</td>
    <td>unknown</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/dialog, /dlg [string]</td>
    <td>Opens a dialog box with the specific string.</td>
    <td>/dlg Hello World!</td>
    <td>Admin(9)</th>
  </tr>
  <tr>
    <td>/infoMessage, /imsg [value] [string]</td>
    <td>Sends an information message into chat (global). Value must be between 1 and 16 (inclusively) and changes the appearance of the message. The command will state 1 and 21, but 17-21 do not seem to have any effect.</td>
    <td>/imsg 1 Server restart in 5 minutes.</td>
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
    <td>/setCustomTitles</td>
    <td>Set your titles manually.</td>
    <td>unknown</td>
    <td>Player(1)</th>
  </tr>
  <tr>
    <td>/setSpecialTitle</td>
    <td>Set your Special title.</td>
    <td>unknown</td>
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