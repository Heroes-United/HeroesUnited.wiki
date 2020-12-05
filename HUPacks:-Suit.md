# Suits are the most useful thing in hupacks.
In order to create your suit you must go to the folder `data/yourpackname/husuits`, and in this folder u should create json file.

**In your json file, you should write this:**
```
{
	"type": "heroesunited:default"
}
```
This sets the type of your costume to the usual one, and type of suit can be changed to the one that adds the mod, for example, the generator rex adds `hugeneratorrex:white_knight`, and with the help of this type, new json settings are added for this suit.

**Then you can choose the material of your suit (iron by default):**
```
{
	"type": "heroesunited:default",
	"armor_material": "diamond" //chain, netherite, turtle and etc.
}
```
For your own armor material u can write this:
```
	"armor_material": {
		"max_damage_factor": 33,
		"damage_reduction": [3, 7, 8, 3], //For helmet, chestplate, leggings, boots
		"enchantibility": 15,
		"equip_sound": "minecraft:item.armor.equip_elytra", //Sound when u equip using RCM
		"toughness": 0,
		"knockback_resistance": 0,
		"repair_item": "minecraft:iron_block", //Put any Item
		"name": "name" //Not needed, but why not
	}
```
Then you can choose how your armor will be called, and how many armor items will be:
```
	"slots": {
		"head": "helmet",
		"chest": "chestplayer",
		"legs": "leggings",
		"feet": "boots"
	}
```
Well, if you want to hide some part of the player's model, write:
```
	"visibility_parts": {
		"head": true,
		"body": true,
		"right_arm": true,
		"left_arm": true,
		"right_leg": true,
		"left_leg": true,
		"head_wear": true,
		"body_wear": true,
		"right_arm_wear": true,
		"left_arm_wear": true,
		"right_leg_wear": true,
		"left_leg_wear": true
	}
```