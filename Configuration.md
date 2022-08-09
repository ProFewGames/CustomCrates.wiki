This is the CustomCrates configuration section, in this section we'll run through the config.yml file and what they mean,
we'll also run through the crate's configuration file and any options that may be applicable in the file. _For ease of use please_
_consider using the navigator on the right-hand side of this page to navigate to the section you're looking for._ This wiki
page is not for the in-game editor.

<br>If you wish to see an example of how crates should be configured please click [Example Crate](https://github.com/ProFewGames/CustomCrates/blob/master/src/main/resources/example_crate.yml)

# config.yml
This is the primary configuration file for CustomCrates this will be where you can modify debug settings and set a different
language (if preferred)
## language

This configuration option takes in an `Enum` type from the list below. Currently, CustomCrates supports the following
languages:
* `SPANISH`
* `ENGLISH`

## debug
Setting this to `true` will print debugging statements to the console. CustomCrates will no longer suppress warning or error
messages, this setting is specifically useful if you're trying to pinpoint any issues you may encounter with the plugin.
When creating a ticket on our Discord server we suggest that you have this option set to `true` and submit logs after
enabling this setting and running `/crate reload` in-game

# default.yml(crate file)

## Crate
This section controls the crate settings.

### identifier
This section accepts any `String` with the exception of `whitespaces`, all whitespaces will be rectified by CustomCrates
automatically into `underscores`. This setting is purely for identification purposes and will not change the in-game display
of the crate. (e.g via `/crate give` that will use this identifier)
Example:
* `Crate.identifier: "Default"`

### display
This section accepts any `String` including `ChatColor` or `Hex Codes`(with 1.16+). This setting will change any visible
text regarding the crate. (e.g when a player previews this crate)
Example:
* `Crate.display: "&3&lDefault Crate"` (Server Versions <1.16)
* `Crate.display: "#1d4fab&lDefault Crate"` (Server Versions >=1.16)

### open-commands
This section accepts a `List` of `String`. This setting will determine the commands that run when a player originally opens
a crate. Keep in mind that these are `NOT` the commands that will execute when a prize is won `ONLY` when a crate is opened.
Example:
* `Crate.open-commands:`<br>
`- "[bc]&e&l%player% &b&lis opening the crate &e&l%crate%"&b&l.`

### block
This section accepts a `Material` of `String` that is a `Block`. This setting is the block that is your crate.
Example:
* `Crate.block: CHEST`

### spin
This section accepts an `Enum` value of `String` from the list found below. The currently available spin types are:
* `CSGO` (This is a CSGO style where 7 prizes can be viewed but only the middle prize is won)
* `ROULETTE` (This is a style where only one prize will spin in the middle of the GUI)
* `NONE` (This is a quick prize option where the crate is instantly opened. This is specifically useful when running pouches)

### spin time
This section accepts a `Long` value. This is the amount of time before the crate is automatically closed. Keep in mind that
each spin time dynamically scales with this spin time to now allot for uneven silence at the end of a spin. This time value
is in `milliseconds` whereas `1 second` = `1000 milliseconds`.
Example:
* `Crate.spin time: 2500` (2.5 seconds)

### open sound
This section accepts a `Sound` value of `String` correlating to your server version. This setting is the sound that plays
when your crate is opened.
Example:
* `Crate.open sound: BLOCK_CHEST_OPEN`

### spin sound
This section accepts a `Sound` value of `String` correlating to your server version. This setting is the sound that plays
when your crate spins. This sound is not played when the `spin` is of type `NONE`.
Example:
* `Crate.spin sound: BLOCK_NOTE_BLOCK_PLING`

### win sound
This section accepts a `Sound` value of `String` correlating to your server version. This setting is the sound that plays
when the spin cycle stops and a prize is won.
Example:
* `Crate.win sound: ENTITY_EXPERIENCE_ORB_PICKUP`

## Key
This section handles the in-game key item that is used to open a crate.<br>
_***Please view the [Item Configuration](https://github.com/ProFewGames/CustomCrates/wiki/Configuration#item-configuration) section by using the navigator on the right OR clicking on the highlighted link***

## Pouch
This section handles the in-game pouch item.<br>
_***Please view the [Item Configuration](https://github.com/ProFewGames/CustomCrates/wiki/Configuration#item-configuration) section by using the navigator on the right OR clicking on the highlighted link***_

## Hologram
This section handles the in-game hologram that appears above this crate. `Note`: Any changes to this section will be visible
upon `restart` or after the execution of the command `/crate reload`

### Lines
This section accepts a `List` of `String`. This is the in-game hologram that appears above the crate. This hologram scales
dynamically with the number of lines you have configured here respectively. Leave this list `empty` if you do not wish to
use CustomCrates built-in holograms<br>
Example:
* `hologram.lines:`<br>
`- "&7(&eRight Click &7to open)"`<br>
`- "&7(&eLeft Click &7to preview)"`

### Items
CustomCrates no longer supports virtual items in holograms. This feature is `to be removed`.

## Prizes
This section controls all of the prizes that appear in the crate.<br> **Note:**
`This item is only virtual inside the crate and is used to represent a prize. If you want to give the player an item when they win this prize please add a GIVE command to the list of prize commands`
<br>_***Please view the [Item Configuration](https://github.com/ProFewGames/CustomCrates/wiki/Configuration#item-configuration) section by using the navigator on the right OR clicking on the highlighted link***_

<br>If you wish to see an example of how prizes should be configured please click [Example Prize](https://github.com/ProFewGames/CustomCrates/blob/master/src/main/resources/example_crate.yml)

### Commands
This section accepts a `List` of `String`. These are the commands that run after a player wins a prize. Use the placeholder
`%player%` in replacement of the player name who won the prize. Keep in mind that this command is executed as `Console`
thus you should not include the `Slash` behind the command you wish to execute unless said command has a `Double Slash`.

<br>** Incorrect **
<br>`"/say Hello World"`
<br>** Correct **
<br>`"say Hello World"`

<br>Example:
* `Prizes.diamond.commands:`
<br>`- "[bc]&e%player% &bhas won &e2&bx &1&lDIAMONDS!"`
<br>`- "minecraft:give %player% diamond 2"`

### Chance
This section accepts a `Double`. This is the chance of a player winning this prize. **Note:** This chance is not out of `100%`
but instead, this chance is out of the sum of all prizes. So if all the chances in your crate's prize pool add up to `50` percent
and you have a prize that has a `0.3` percent chance, then the chance of the said player winning said prize is actually `0.3/50`
or equivalent to `1.5` percent. If you wish to keep it simple at `100` percent then ensure all of your prize chances add up
to `100` percent.
<br>Example:
* `Prizes.diamond.chance: 50.0`

### Give Item
This section accepts a `Boolean`. If set to `true`, when this prize is won the display item is given to the player. Otherwise,
if `false` this will do nothing.
<br>Example:
* `Prizes.diamond.give item: true`

# Item Configuration

## Item
This section accepts a `Material` of type `String`. Since this is version-dependent you'll have to search a Material list
for the version of your server.
<br>Example:
* `item: DIAMOND`

## Durability
This section accepts a `Short` value. This is how damaged the item is. Every item has different durability so you'll
have to experiment with this value or look up item durability.
<br>**This section is completely optional and can be left empty. Default: 0**
<br>Example:
* `durability: 0`

## Amount
This section accepts an `Integer` value. This is how many of the item there is.
<br>**This section is completely optional and can be left empty. Default: 1**
<br>Example:
* `amount: 1`

## Name
This section accepts a `String` value and can contain `ChatColor` or `Hex Color`. This is the display name of the item.
<br>**This section is completely optional and can be left empty. If you want no name for this item you can input this as " "**
<br>Example:
* `name: "&b&lDIAMONDS!!"`
* `name: " "` (This will give the item no name and will appear as blank)

## Glow
This section accepts a `Boolean` value. This will determine if the item is "glowing". Glowing is a fake enchantment that
is applied to the item to give it the enchantment effect, this fake enchantment will not appear in the item's lore.
<br>**This section is completely optional and can be left empty. Default: false**
<br>Example:
* `glow: false`

## Unbreakable
This section accepts a `Boolean` value. This will determine if the item is unbreakable or not. If this option is true
then an indicator will appear on the item as "Unbreakable" if you wish to remove this indicator but still keep the
item as unbreakable then adds the corresponding flag in the flags section of this item. View [this](https://github.com/ProFewGames/CustomCrates/wiki/Configuration#item-flags) for more flag information.
<br>**This section is completely optional and can be left empty. Default: false**
<br>Example:
* `unbreakable: false`

## Lore
This section accepts a `List` of type `String`. This is the list of lore that appears on the item respectively.
<br>**This section is completely optional and can be left empty.**
<br>Example:
* `lore:`
* `- "&b&lOnly the gods shall hold the power of this item"`
* `- "&b&lFound in the ruins!"`

## Custom Model Data
This section accepts an `Integer` value. This section is only applicable to server versions `1.14+`, configuring this section
on other versions will not do anything. This setting will determine the model for the item that is configured from the
server's resource pack. In other words, this will show a custom texture on the item from a resource pack.

<br>If you wish to explore custom model data further and create your own textures please join our discord.

<br>**This section is completely optional and can be left empty.**
<br>Example:
* `model: 0`

## Item Flags
This section accepts an `Enum` of type `String` as the flag name and a `Boolean` as containing the flag.
You can find a list of item flags [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html).
This setting determines the flags that the item will have. (e.g Hide Enchantments, Hide Unbreakable, etc...)
<br>**This section is completely optional and can be left empty.**
<br>Example:
* `flags.enchant.name: HIDE_ENCHANTS`
* `flags.enchant.value: true`

## Enchantments
This section accepts an `Enum` of type `String` as the enchantment name and an `Integer` as the level. You can find a list
of enchantments [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html). This setting
determines the enchantments with the level that an item has.
<br>**This section is completely optional and can be left empty.**
<br>Example:
* `enchantments.protection.name: PROTECTION_ENVIRONMENTAL`
* `enchantments.protection.level: 3`

## Leather Armor Color
This section accepts an `Enum` of type `Color` as of version `5.0.0` manual configuration of color is `not possible` thus
users are advised to use the `in-game` editor to input the leather armor color. This can be achieved by first selecting
any piece of `Leather Armor` as the material in the `item editor` then an `ink sac` will appear in the `Inventory` once
you click on that `ink sac` a dialog will prompt you to enter `RGB values` for the armor color. Located `below` is an example
of how you should enter RGB values. Click [here](https://g.co/kgs/b4Sn8Q) for an RGB color picker.
<br>Example:
* `255, 0, 0` (Red)
* `0, 251, 255` (Aqua)
* `0, 255, 47` (Green)

## Custom Heads
This section accepts a `UUID` as `String` OR a `Base64` value from [here](https://minecraft-heads.com/). This will apply
a head skin texture to the player's skull. In order for this texture to be applied, you must ensure your `item` is a `player skull`
<br>Example:
* `owner: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZjhhYzFmYjYzODlhZjlkZDZlYzE1YjFjMjA0N2Q5NjdmZmVmMDI4NDAzMzBjYmIyOWIwZDFhNGE5NTRkNWMxOCJ9fX0=` (Pepe Bass64 Skin)
* `owner: 069a79f4-44e9-4726-a5be-fca90e38aaf5` (Notch UUID Skin)