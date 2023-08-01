# Settings
- Speed unit: changes the unit of speed for the wind across the entire site
- Holes: Choose the number of holes on the course you are playing. You will not be able to enter any more wind pairs once you hit the number of holes
- Reset hotkey: Will clear the wind history when pressed. Enter your LiveSplit reset hotkey if you are using LiveSplit (make sure to turn on Global Hotkeys in LiveSplit)

# Entering wind pairs
As the wind for each hole is shown in-game, you can enter them by either: 
- clicking on the corresponding direction and speed buttons
- typing a string into the Text Mode input which represents that wind, and pressing Enter
  - for example: `9n`, `SE 16`, `0?` or `0/` (unknown direction)

The direction and speed buttons also double as an indication of what the wind on the next hole could be (each shown option is equally likely).
| ![image](https://github.com/vncz14/windtracker-vue/assets/57498723/76c869f5-6c52-456c-b86d-6ce5991b49d3) | 
|:--:| 
| On Hole 7, there is a 50% chance of northwesterly wind, and a 20% chance of 12mph wind. |
> Protip: Wind with speed 0 does in fact have a direction; you can tell by looking at which way the flag is blowing. But if you hadn't paid attention to the direction or you just weren't certain, you can opt for an unknown direction.

# Editing the history

As you enter wind pairs, they will show up in the history underneath the direction and speed buttons.

If you make a mistake, you can click on
