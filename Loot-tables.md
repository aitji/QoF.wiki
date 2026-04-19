# What are Loot tables?

"Loot tables are technical [JSON](https://minecraft.wiki/w/JSON) files that are used to dictate what items should generate in various situations, such as what [items should be in naturally generated containers](https://minecraft.wiki/w/Chest_loot), what [items should drop when breaking a block](https://minecraft.wiki/w/Drops) or [killing a mob](https://minecraft.wiki/w/Drops), [what items can be fished](https://minecraft.wiki/w/Fishing), and more..."<sup><a href="https://minecraft.wiki/w/Loot_table">[1]</a></sup>

# QoF's Loot tables

In the QoF `(Quality of Feature)` addon, we include loot tables for certain mobs that normally do not drop items, or adjust drops to make more sense while still preserving the vanilla feel.

| Mob Loot | Formula | Drop |
| -------- | ------- | ---- |
| <img alt="Goat" src="https://minecraft.wiki/images/Goat_%28two_horns%29_JE1_BE1.png?a5c0c" width="65px"> | $P(\text{drop}) \in \langle 1,\ 2 + L \rangle, \quad L \in \langle 0,\ \text{Looting} \rangle$ | Raw Mutton |
| | **Goat on Fire** will cook `Raw Mutton` into `Cooked Mutton`, Looting affects the Loot |
| <img alt="Silverfish" src="https://minecraft.wiki/images/Silverfish_JE1_BE1.gif?d40a7" width="55px"> | $P(\text{drop}) = \frac{1}{5} = 20\%$ | String |
| | Silverfish Loot's Only drops when killed by a **player or pet**, Looting affect the Loot |
| <img alt="Sniffer" src="https://minecraft.wiki/images/Sniffer_sniffsniff.gif?36ccd" width="85px"> | $P(\text{Drop}) = 1$ | Moss Block |
| <img alt="Piglin Brute" src="https://minecraft.wiki/images/Piglin_Brute_JE1_BE1.png?5d4a0" width="50px"> | $P(\text{Drop}) \in \langle 0,\ 1 \rangle$ | Gilded Black Stone |
