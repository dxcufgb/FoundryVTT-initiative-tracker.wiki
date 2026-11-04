# Troubleshooting

**I don't see the tracker.** It's off until you turn it on: **Configure Settings → Dxcufgb's Initiative Tracker → Show the initiative tracker**. Players only see it once the combat has started.

**It's somewhere I can't reach.** Double-click the grip to put it back in its default spot. If you can't see the grip at all, turn **Show the initiative tracker** off and on again, or run `game.modules.get("dxcufgbs-initiative-tracker").api.resetLook()` in the console (F12).

**No health bars.** Health comes from each token's **first bar**. If a token's first bar isn't its HP, the tracker shows whatever that bar is. Players only see the health the GM allows (**Health players can see**).

**A combatant's turn was skipped.** With **Skip dead combatants' turns** on, dead combatants (defeated, Dead, or an NPC at 0 on its first bar) are skipped. Use **Go to Turn** (right-click the token) to give them their turn, or switch the setting off.

**The turn-order numbers on tokens are missing.** **Turn order on tokens** must be on, the combat must have started, and the token must be on the scene you're viewing.

**Something else.** [Open an issue](https://github.com/dxcufgb/FoundryVTT-initiative-tracker/issues) with your Foundry version, system, and what you did.
