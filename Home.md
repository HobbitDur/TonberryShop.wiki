# Shop.bin doc
The file shop.bin is composed of 20 shops, each shop having 16 items. Each item as 2 values: The item itself, and the rarity. When "rare" is checked, the item will be shown in shop only if the player as the ability "Familiar" of tonberry.

Items description:
| Data size   | Description |
| ----------- | ----------- |
| 1 byte      | Item ID     |
| 1 byte      | Rarity _<br/><br/> 0x00 - Rare <br/> 0xFF - Common_        |


Shop description:
| Data size   | Description |
| ----------- | ----------- |
| 2 bytes     | Items Description n°1     |
| 2 bytes     | Items Description n°2     |
| 2 bytes     | Items Description n°3     |
| 2 bytes     | Items Description n°4     |
| 2 bytes     | Items Description n°5     |
| 2 bytes     | Items Description n°6     |
| 2 bytes     | Items Description n°7     |
| 2 bytes     | Items Description n°8     |
| 2 bytes     | Items Description n°9     |
| 2 bytes     | Items Description n°10     |
| 2 bytes     | Items Description n°11     |
| 2 bytes     | Items Description n°12     |
| 2 bytes     | Items Description n°13    |
| 2 bytes     | Items Description n°1     |
| 2 bytes     | Items Description n°1     |

