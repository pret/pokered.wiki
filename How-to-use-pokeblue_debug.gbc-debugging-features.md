### Entering the Debug Menu
On the title screen, press Select to access the debug menu, which has two options:

<img width="274" alt="image" src="https://github.com/user-attachments/assets/eec06073-49d3-4e75-a600-8f9929c83d52">

### FIGHT
Selecting the FIGHT option prompts you to nickname your Rhydon, then takes you to a battle with a wild Rhydon:

<img width="479" alt="image" src="https://github.com/user-attachments/assets/1a0029a0-75fd-4f6c-8775-cb2da5e7e626">

Whatever move you select, Rhydon will instead use Pound. Rhydon is the only Pokémon in your party. Your Item menu is not intitialized and is filled with garbage data. Ending the battle (win, lose, or run) starts the cycle over again. You must reset the game to leave the battle loop.

Many of the parameters of the debug battle can be modified in [`debug_menu.asm`](https://github.com/pret/pokered/blob/master/engine/debug/debug_menu.asm).

### DEBUG

Selecting the DEBUG option prompts you to nickname your party members, then brings you to the end of Oak's introduction speech. Your player name is NINTEN. You begin the game outside your house, not in your bedroom.

You start out with a full party that knows most field moves (Cut, Fly, Surf, Strength, and Dig), a complete Pokédex, all Fly locations available, and 7 badges. All of this can be edited in [`debug_party.asm`](https://github.com/pret/pokered/blob/master/engine/debug/debug_party.asm).

While walking in the overworld, hold B to prevent wild Pokémon encounters and prevent NPC trainers from seeing you. You can still initiate a trainer battle while holding B by talking to the trainer. Some scripted battles cannot be avoided in this way (e.g. vs. Rival in Cerulean City).