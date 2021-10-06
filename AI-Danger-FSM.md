This is the Finite State Machine (FSM) for the enemy AI. 
The AI has five states - Idle, Move, Attack, Block, Retreat.

The Idle state is the default state for enemy AI. In this state, the AI has not detected a player, and will regularly "Patrol" the platform / area around it.

When a player fires their weapon, hurts an enemy (either the enemy in question, or a nearby enemy), or approaches an enemy, this will trigger the AI to move into either the "Move" or "Attack" states.

The "Move" state becomes active when the enemy has been alerted to the presence of the player, but is not within the effective range of attack. This will vary depending on different AI types - eg, an enemy with a ranged attack will have a larger effective attack range than an enemy with a melee attack.

Once the player is within effective attack range, the AI will switch to "Attack" mode. This begins the fight between the enemy and the player. From this state the AI may move to the "Block" or "Retreat" states upon taking damage, or "Move" if the player repositions out of the AI's attack range.

Upon receiving damage (or some other programmatic factor), the AI may choose to switch to the "Block" state in an attempt to stay alive. The AI may also switch to the "Retreat" state to get a better fighting chance against the player, either to increase the distance between the AI and player, or to take advantage of the environment (eg, traps).

![TITE_AI_FSM drawio](https://user-images.githubusercontent.com/8490448/136165707-2f68cde1-4c10-4ff5-90d6-17cf9fad738f.png)

Should the player retreat off-screen or receive a game over, the AI reset to their idle state.



