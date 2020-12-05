# Superpower creation is very easy!
Superpower should be in `data/yourpackname/husuperpowers`
First of all you'll need a JSON object where you can "list" all the abilities you want to have.
```
"abilities": {

}
```
Every ability needs its own JSON object, so inside this list you can add another JSON object.
```
"abilities": {
   "ability_one": {
      "ability": "hugeneratorrex:breach" //You can only use abilities from mods (For example, Generator Rex)
      "active": true // Our ability can be left as it is, or made always active
      "hidden": true, // The ability is not visible in the gui
   }
}
```
# Result
![Result!](https://cdn.discordapp.com/attachments/784484778484957245/784731253273919518/unknown.png)
```
{
	"abilities": {
		"ability_one": {
			"ability": "hugeneratorrex:breach"
			"active": true,
			"hidden": true
		}
	}
}
```