## Money Commands
**void givePlayerMoney(Player p, double amt)**

`Gives a player on the server money. amt is provided as standard Dollar currency, (dollars).(cents)`
* **Player p** - `The player instance to give the money to.`
* **double amt** - `The money amount to give or take. (Use a negative value to remove money from the player.)`

***

**void givePlayerMoney(String p, double amt)**

`Gives a player on the server money. amt is provided as standard Dollar currency, (dollars).(cents)`
* **String p** - `The player to give the money to. Since this is a string, you must supply the user's name as is registered on the Minecraft authentication servers. This is case-sensitive.`
* **double amt** - `The money amount to give or take. (Use a negative value to remove money from the player.)`

***

**double getPlayerMoney(Player p)**

`Retrieves a player's balance from the server.`
* **Player p** - `The player instance to obtain the balance of.`
* **Returns:** The requested player's balance. -$1 on error.

***

**double getPlayerMoney(String p)**

`Retrieves a player's balance from the server.`
* **Player p** - `The player to obtain the balance of. Since this is a string, you must supply the user's name as is registered on the Minecraft authentication servers. This is case-sensitive.`
* **Returns:** The requested player's balance. -$1 on error.

***

## Bank Commands
**void givePlayerBankMoney(Player p, double amt)**

`Deposits money into a player's bank account on the server. amt is provided as standard Dollar currency, (dollars).(cents)`
* **Player p** - `The player instance to give the money to.`
* **double amt** - `The money amount to give or take. (Use a negative value to remove money from the player's bank account.)`

***

**void givePlayerBankMoney(String p, double amt)**

`Deposits money into a player's bank account on the server. amt is provided as standard Dollar currency, (dollars).(cents)`
* **Player p** - `The player to give the money to. Since this is a string, you must supply the user's name as is registered on the Minecraft authentication servers. This is case-sensitive.`
* **double amt** - `The money amount to give or take. (Use a negative value to remove money from the player's bank account.)`

***

**double getPlayerBankMoney(Player p)**

`Retrieves a player's bank balance from the server.`
* **Player p** - `The player instance to obtain the bank balance of.`
* **Returns:** The requested player's bank balance. -$1 on error.

***

**double getPlayerBankMoney(String p)**

`Retrieves a player's bank balance from the server.`
* **Player p** - `The player to obtain the bank balance of. Since this is a string, you must supply the user's name as is registered on the Minecraft authentication servers. This is case-sensitive.`
* **Returns:** The requested player's bank balance. -$1 on error.

***

## Monster Commands

**Monster spawnAdjustedMonster(MonsterType mt, Location loc)**

`Spawns a new monster with the difficulty automatically tailored to the depth level it is spawned at.`
* **MonsterType mt** - `The monster type to spawn.`
* **Location loc** - `The location the spawn will occur at.`
* **Returns:** - `The newly spawned difficulty-adjusted monster.`

***

**Monster autoAdjustMonster(Monster m)**

`Takes a monster in the world and adjusts the difficulty of it appropriately based on its depth level.`
* **Monster m** - `The monster to modify.`
* **Returns:** - `The same monster, but adjusted for difficulty.`

***

**Monster adjustMonsterDifficulty(Monster m, MonsterDifficulty newdiff)**

`Takes a monster in the world and sets the difficulty to a newly defined difficulty.`
* **Monster m** - `The monster to modify.`
* **MonsterDifficulty newdiff** - `The new difficulty level this mob will be adjusted to.`
* **Returns:** - `The same monster, but adjusted for difficulty.`

***

**MonsterDifficulty getMonsterDifficulty(Monster m)**

`Gets the difficulty level of a monster.`
* **Monster m** - `The monster to check.`
* **Returns:** - `The difficulty level of the requested monster. `

***
##Hardened Item Commands
**boolean isHardenedItem(ItemStack i)**

`Returns true if the item provided has "Breaks Remaining".`
* **ItemStack i** - `The item to check.`
* **Returns:** - `true if the item has "Breaks Remaining".`

***

**int getHardenedItemBreaks(ItemStack i)**

`Returns the number of Breaks Remaining on a Hardened Item.`
* **ItemStack i** - `The item to check.`
* **Returns:** - `The number of "Breaks Remaining".`


***

**ItemStack breakHardenedItem(ItemStack i)**

`Breaks down a hardened item by 1 break.`
* **ItemStack i** - `The item to check.`
* **Returns:** - `The item with 1 less break remaining. Note this function does not handle the actual breaking of the item, just reduces the number by 1.`

***

**ItemStack breakHardenedItem(ItemStack i, Player p)**

`Breaks down a hardened item by 1 break. Also announces to a player when the item is close to breaking.`
* **ItemStack i** - `The item to check.`
* **Player p** - `The player to send a message to.`
* **Returns:** - `The item with 1 less break remaining. Note this function does not handle the actual breaking of the item, just reduces the number by 1.`

***
##Combat Commands
**double getModifiedDamage(double dmg_amt, LivingEntity p)**

`Returns the new amount of damage that will be dealt.`
* **double dmg_amt** - `The damage to calculate reduction for.`
* **LivingEntity p** - `The player/entity to calculate the damage for.`
* **Returns:** - `The modified amount of damage that should be dealt. Note this function does not handle the actual damage dealing, it simply gives you the new calculated value.`


***
##Spleef Commands
**boolean isPlayingSpleef(Player p)**

`Returns true if the player mentioned is currently playing a spleef game.`
* **Player p** - `The player to check.`
* **Returns:** - `true if the player is playing or is registered in a spleef game (Registered players include players out of a game that is still in progress.)`

***
##Friendly Name Commands
**String getLocalizedItemName(ItemStack i)**

`Converts an Item Stack's name to something even a regular player can understand. Gets rid of nasty enum names.`
* **ItemStack i** - `The item to check.`
* **Returns:** - `The player-readable item name, formatted with capital letters after each space and the first letter with the rest of the letters lowercase. (Example: Awkward Potion)`

***