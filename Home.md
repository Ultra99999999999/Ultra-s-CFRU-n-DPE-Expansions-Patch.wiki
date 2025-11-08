# Ultra's Cfru n' Dpe Expansions Wiki

## 1. General Information
## 2. Important Flags and Variables

# 1) General Information

## Counts
* There are 1439 Pokémon entries (Alternate Forms count as different Pokémon)
* There are 779 Item Entries, with the 3 last ones being Free Space
* There are 893 Move Entries, be careful when editing Z-Moves and G-Max, they can break easily
* There are 255 abilities Entries, **BUT** some abilities are hardcoded to certain Pokémon
Ex: Palafin will always have Zero to Hero

## Red NPC
In Pallet Town map (3,0) there is a Red NPC that gives you acess to the Debug Menu
for easy testing, feel free to remove it.
Debug Screen Offset 0x10456BF

## Tera Icon table
At offset 0x800000 There is a custom table that contains all Tera Type icons used
on the summary screen, feel free to remove it, as it doesnt break anything.

## Battle Gimmicks Bugs
Battle Gimmicks such as Mega Evolution and Dynamaxing will break if used together.
EX: A Pokémon holding its Mega stone is unable to Dynamax/Gigantamax.

## Follower Pokémon
Follower Pokémon don't work, they *can* be activated but their Palettes wont be loaded
correctly.