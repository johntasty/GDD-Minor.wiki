# Health System
A simple but extremely versatile Health System that can be used on both Enemies, the Player, and even environment assets!
It has a core health, damage and heal system, and utilizes Unity Events so that its endlessly versatile.

# Editor Variables
First, the simple stuff. There are only two variables editable from the editor. Self explanatory, the amount of base health the unit has, and the invincibility time between hits. 

![image](https://github.com/johntasty/GDD-Minor/assets/94906020/36b0fe39-8dfc-417d-abb4-c146b7e7e859)

# Functions 
In order to damage or heal a unit with this script by say, 10, simply call `health.DecreaseHealth(10)`or `health.IncreaseHealth(10)`respectively (after using GetComponent to get the health script). Health is capped at the value set at Max Health, and if it goes below zero, Die is called. Which brings me to the second part of this script.

# Unity Events
Instead of a simple function called when the player dies, I call a Unity Event. This allows this script to be used for all assets with health, and each have different behaviors. 

There are two Unity Events, one for taking damage, and one for death. Here you can hook up behaviors needed for each. 
For example:
* On Damage, you can link a particle system to the Unity Event, and make it play 
* On Death, you can set it to destroy the object or, play an animation
* You can even call functions on other scripts! So if you want to have a specific function called on player death (say, show “You Died” screen), that function can be in the Player script, and be called from the Unity Event

Plus a lot more! 

![image](https://github.com/johntasty/GDD-Minor/assets/94906020/4f00ddc8-3116-44a8-a2be-b3e71a268c0d)

-Peter
