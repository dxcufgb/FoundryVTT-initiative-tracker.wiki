# For the GM

The GM sees everything players see, plus the hidden combatants (faded), everyone from the first turn, everyone's health, initiative numbers, the counter of hostiles left, and a few buttons and tools. The buttons follow the **Show buttons** setting.

## Buttons

- **Roll NPCs** (a d20 with a number): shows while any NPC in the combat hasn't rolled initiative; one click rolls them all (Foundry's own Roll NPCs).
- **Previous / next turn**, and **Begin combat** before the combat has started.
- **End turn**, on the turn of any combatant you own.
- **The list icon:** opens Foundry's full combat tracker.

## Hostiles left

The red pill with a skull and a number, under the round: how many hostiles are still standing (not defeated, not unconscious or dead, and not at 0 on their first bar). GM only: players never see it. Switch it with **Show hostiles left**.

## Go to Turn

**Right-click** a token in the tracker for its menu: **Go to Turn** makes it that combatant's turn, in the current round. It works on dead combatants too, and isn't skipped.

## Skipping dead combatants' turns

World setting **Skip dead combatants' turns** (on by default). When the turn moves on to a dead combatant, it moves straight past it — and past any more dead ones after it. Each step is an ordinary next turn, so turn-based effects and other modules see every turn pass.

- **Dead** means: marked defeated, the Dead status, or an NPC at 0 on its first bar. Unconscious alone is not dead: an NPC knocked out (or asleep) with HP left keeps its turn.
- **Player characters at 0 are never skipped** — they make death saves.
- **Stepping back** onto a dead combatant, or using **Go to Turn** on one, keeps its turn.
- If everyone left is dead, it stops instead of looping.

## Ending the encounter

World setting **Ask to end the encounter** (on by default). When the last hostile falls — defeated, unconscious or dead, or at 0 on its first bar — you're asked whether to end the encounter. **End encounter** ends it like Foundry's own End Combat; **Keep going** is the default. It asks once each time the last one falls. With several GMs online, only one is asked.

## Health players can see

World setting **Health players can see:** only their own (default), their own and friendly tokens, or everyone's. Health always comes from each token's **first bar**, so it works in any system.

## Hidden combatants

Players never see combatants you hide in Foundry's combat tracker (the eye icon), unless they own them — not in the tracker and not in the turn-order numbers on tokens. A token you only hid on the map still shows for players, faded.

In the first round players see only their own and allied combatants (player-owned or Friendly) from the start; hostile and neutral ones appear, with their turn-order number on the map, when their turn comes up, so the order isn't given away before then. See [For Players](For-Players#who-you-see).
