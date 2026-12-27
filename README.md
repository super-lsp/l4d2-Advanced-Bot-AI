# Advanced-Bot-AI
An addon for L4D2, use script AI to improve survivor bots.

## Fork fixes (4.2.1)
- Bots no longer select a dominated survivor as their attack target. Rescue logic now targets the special infected controlling the teammate.
- `BotAttack`, bot fire-state, shove and ping-attack paths reject survivor targets, including `targetLocked` pings.
- Bot spread-compensation and `applyDamageEx`/`applyDamage` no longer apply script damage to survivors.
- Restored `damageTable.DamageDone = 0` on bot-to-survivor damage and set `sb_friendlyfire 0` on initialization.
- Downed/hanging teammates are looked at for revives instead of being passed to `BotAttack`.

## License
- **Original Code**: Licensed under [MIT](LICENSE).  
- **Third-Party Code**:  
  - `vslib` by Rayman1103 retains its original [MIT](scripts/vscripts/rayman1103_vslib/easylogic.nut).  
  - You must preserve Rayman1103's copyright notices in all copies or derivatives.