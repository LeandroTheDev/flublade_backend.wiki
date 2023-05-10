## Creating a world

Do you need
> name
> > Name of the world

> event 
> > Events in the world ex: player spawnpoint, loot, others.

> npc
> > NPC's that will spawn in the world

> enemy
> > Enemys that will spawn in the world

> list??
> > The list is the tilesets of the world

Examples

- name: 
> "prologue"
- event:
> {"player": {"positionx": "34","positiony": "200"}}
- npc:
> {"npc0": {"name": "wizard","talk": ["dialog_npc_wizard_prologue1","dialog_npc_wizard_prologue2"],"event": "skillShop","positionx": "85","positiony": "130"}
}
- enemy:
> {"enemy0": {"name": "small_spider","damage": 1,"life": 5,"mana": 2,"armor": 0,"strength": 1,"agility": 3,"intelligence": 2,"level": 1,
"xp": 1,"positionx": "375","positiony": "200","buffs": ["healthTurbo"],"skills": [{"name": "poisonous","tier": 1}]},
- list:
> > > list1: [2,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,2]


> > > list2: [2,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2]


> > > preview: 

> > > ![image](https://github.com/LeandroTheDev/flublade_backend/assets/106118473/0b5f4e18-852e-4525-ab5c-e7b800bd7bad)

