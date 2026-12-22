# Son Kandil

*First-person action set in Anatolian and Turkic folklore*  
Solo project by **Batuhan Tunç** · `Unity 6.3 LTS` `C#` `URP` `NavMesh`

![The caravanserai at night and the last burning lamp in the Son Kandil main menu](images/caravanserai.png)

Erlik Han has swallowed the sun. A watchman leaves the ruins of a caravanserai with the last oil lamp in his left hand and a flintlock in his right.

## One flame, three uses

I built the game around a resource the player can see in their hand. The flame lights the way, powers attacks and opens routes through the world. It fades over time. The embers that fallen enemies leave behind feed it again.

In Ergenekon, three cold forges stand between you and the iron gate. Light a forge with the lamp and you have to defend it. Win the fight and molten iron runs toward the gate. Once all three forges are burning, the gate melts away.

<p><img src="images/eclipse.png" width="49%" alt="The black sun above the Ash Steppe"> <img src="images/bozkurt.png" width="49%" alt="Bozkurt on the route through the snow in Ergenekon"></p>

## The journey

The four chapters of **Yolculuk** take you from the ash steppe through a flooded underground city, over the frozen valley of Ergenekon and into Erlik Han’s palace. Between chapters, you choose a gift to carry forward. You can return to any chapter from the map without overwriting your campaign.

<p><img src="images/tepegoz.png" width="49%" alt="Facing Tepegöz among the forges of Ergenekon"> <img src="images/erlik-han.png" width="49%" alt="The fight with Erlik Han in the palace"></p>

## How I built it

- **Enemy behavior** · Eight creature types patrol, investigate sounds and alert nearby allies. I used `NavMesh` for navigation and limited how many enemies can attack at once.
- **Boss encounters** · Tepegöz and Erlik Han choose attacks based on distance and change tactics as their health falls. I defined their phases and move sets in `ScriptableObject` assets.
- **Combat and animation** · I paired rigged first-person arms and weapons with sprite enemies. Their poses signal incoming attacks so the player can react.
- **Game state** · Hearths serve as checkpoints. Completed chapters, equipment and gifts carry over between sessions.

## Defend the caravanserai

The original defense game lives on in two modes. **Nöbet** lasts five nights. **Sonsuz** continues for as long as the gate holds. Turning up the flame draws more travelers to safety and brings a larger siege to your door.
