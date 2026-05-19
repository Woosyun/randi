# randi
> **Status:** Draft  
> **Description:** random defense game  

---

## GamePlugin
### Components
### Resources
* `Map` - x, y, width, height of background map
* `Path` - x_left, x_right, y_top, y_bottom of path
### Events
### Messages
* `RenderMapMessage` - To draw the map, *should render before characters rendering?*
### Systems
| function | arguments | description |
| :--- | :--- | :--- |
| `render_map` | `Map` | render map |

---

## CharacterPlugin: GameaPlugin
### Components
* `Hero` - attack power, magic spells, id for asset?
* `Selected` - represents selected heroes
* `Monster`
* `HP`
* `Armor` - physical attack resistance
* `MR` - magical attack resistance
* `Debuff` - debuff from hero to monster
* `Location` - location of character
* `Speed` - speed of character
### Resources
* `StageLevel` - represents level of stage
* `MosntersToCreate` - represents number of monster to create for this level
* `CreatedMonsters` - represents number of existing monsters
* `ArmorPenetration` - penetration value for armor
* `MagicPenetration` - penetration value for magic resistance
### Events
### Messages
### Systems
| function | arguments | description |
| :--- | :--- | :--- |
| `render_monsters` | monsters | render monsters
| `spawn_monster` | `StageLevel`, `MonsterToCreate`, `CreatedMonsters` | spawn a monster. also check end condition |
| `despawn_monsters` | `CreatedMonsters`, monsters | despawn dead monsters |
| `stage_level_up` | `StageLevel` | go to next stage |
| `attack_monster` | monster, `Attack`, `CreatedMonsters` | reduce monster HP |
| `debuff_monster` | monster, `Debuff` | debuff monster |
| `refresh_monster` | monster | refresh monster about debuff, location(?) |

| function | arguments | description |
| :--- | :--- | :--- |
| `spawn_hero` | id | spawn new hero |
| `despawn_hero` | hero | despawn hero |
| `move_hero` | hero, mouse input | modify speed of hero |

---

### Diagram
```mermaid
graph TD
    GameStart --> B[render_map]
    A[rerender_map] -->|RenderMap| B
```
