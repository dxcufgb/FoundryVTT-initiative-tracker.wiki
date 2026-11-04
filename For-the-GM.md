# For the GM

The GM sees everything players see, plus the hidden combatants (faded), everyone's health, and a few buttons and tools. The buttons follow the **Show buttons** setting.

## Buttons

- **Roll NPCs** (a d20 with a number): shows while any NPC in the combat hasn't rolled initiative; one click rolls them all (Foundry's own Roll NPCs).
- **Previous / next turn**, and **Begin combat** before the combat has started.
- **End turn**, on the turn of any combatant you own.
- **The list icon:** opens Foundry's full combat tracker.

## Go to Turn

**Right-click** a token in the tracker for its menu: **Go to Turn** makes it that combatant's turn, in the current round. It works on dead combatants too, and isn't skipped.

## Skipping dead combatants' turns

World setting **Skip dead combatants' turns** (on by default). When the turn moves on to a dead combatant, it moves straight past it — and past any more dead ones after it. Each step is an ordinary next turn, so turn-based effects and other modules see every turn pass.

- **Dead** means: marked defeated, the Dead status, or an NPC at 0 on its first bar.
- **Player characters at 0 are never skipped** — they make death saves.
- **Stepping back** onto a dead combatant, or using **Go to Turn** on one, keeps its turn.
- If everyone left is dead, it stops instead of looping.

## Ending the encounter

World setting **Ask to end the encounter** (on by default). When the last hostile falls — defeated, unconscious or dead, or at 0 on its first bar — you're asked whether to end the encounter. **End encounter** ends it like Foundry's own End Combat; **Keep going** is the default. It asks once each time the last one falls. With several GMs online, only one is asked.

## Health players can see

World setting **Health players can see:** only their own (default), their own and friendly tokens, or everyone's. Health always comes from each token's **first bar**, so it works in any system.

## Hidden combatants

Players never see hidden combatants, nor tokens you hid on the map (unless they own them) — not in the tracker, not in the turn-order numbers on tokens, and not in the hostile counter.
