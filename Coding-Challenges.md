This page is specifically dedicated to singling out important coding challenges in the upcoming sprint. There are a handful of coding tasks which need to be completed in order to bring our game into a demo-state.

[Gamer to Game Developer series](https://www.youtube.com/watch?v=lRzDyY5G0uY&list=PLwyZdDTyvucwjwqucleVQB7U12H2JPvg5)
If you're completely new to Unity and want to hop into coding for us, watch 12 of these *very short* videos a day for about a week. At that point, you should be pretty ready to start problem solving at Zandy level. (I'm really not kidding.)

# Main Character
Firstly, the main character, once conceptualized, needs to be modeled and rigged, and then specifically coded for. Because we are using an innovative Inverse Kinematic skeleton for controlling character movement, any code we make before that model is created (for instance, code created for a dummy placement model) should work fine for any rigged humanoid creature (ideally). If you want to work on the main character, you need to learn a few primary things about his current code first. I recommend you take a look at some of the resources I've used so far in assembling the current code:

## Resources

[AJTech Stealth Game Tuts](https://www.youtube.com/watch?v=ona6VvuWLkI) 
This short series on making a stealth engine in Unity has alot to do with the current player controller, and understanding the logic in these videos should make it pretty easy for you to debug the current code.

[Third Person Cover System](https://www.youtube.com/watch?v=XHTmSVasQO0)
This is a pretty long series that I sort of jumped to the end of to learn about dynamic cover systems. The current cover system mirrors this one in idea, but I didn't reference his code, just his methodology, so these videos would probably help better understanding the core idea but not necessarily my code.

[Gamer to Game Developer series](https://www.youtube.com/watch?v=lRzDyY5G0uY&list=PLwyZdDTyvucwjwqucleVQB7U12H2JPvg5)
Again, if you're completely new to Unity, you probably shouldn't be working on the project until you've run through a good hundred of these videos. They are each only about 3 to 10 minutes long, so 2 hours a day for a week should go a really long way.

## Main Character Current Programming Challenges

As it stands, to make a very basic level demo for this game we will need to have a much more complete version of the current character controller. To see what things the controller can currently do, please refer to the videos I've posted in the Facebook Album which are updates about that specifically. The following are the upgrades needed to take us to what I would consider a "done" state for this sprint.

* **Stealth Engine Polish**
Currently the stealth engine is working in a few temporary ways. The character can sneak, and when he approaches a wall (cover system) he ducks on the wall. The problem is currently he's just minorly clipped through the floor because I'm using a primitive model. Soon I will be finishing a temporary humanoid rigged model and the next step will be figuring out how to get him to duck dynamically based on how high the wall he's hiding behind is, and to bend his legs instead of just sinking into the ground. I believe this will be really important to knock out ASAP as sneaking is the main point of the game and the more time we have to assess and polish this, the better this game will be received by an audience.

* **Object Interaction**
Every game character has tools to interact with his world. Currently, our character is able to pick up certain items, and his hands will snap to handles the model team puts on those objects (so that we don't have to animate every new object, and to take advantage of Inverse Kinematics I've already built). Now the racy thing is making him be able to do things with those objects. Triggering animations, having functions happen in sync with animations, even figuring out what those objects do in the first place when held is something we need to decide cleanly early on. Fixing a bunch of code later is doable but it's better to try to get it right now. There's going to need to be a lot of thought around what kind of code architecture we want for equipped, or otherwise actionable, objects.

* **Cartoon Run Functionality**
One major idea in this game is that the main character, once he's acquired his special shoes, can permanently run off of cliffs for a sustained amount of time (I'm guessing about three seconds) losing and gaining no altitude, running as though he's still on the ground. After three seconds, if he hasn't returned to solid ground and he isn't over any solid ground, he will do a death animation and fall straight down to his doom. This is a throwback to SheepRaider, but for those of us who haven't played it, think about old Looney Tunes gags where Wiley Coyote doesn't notice there's no ground below him for a bit. I predict there are going to be conflicts as far as gravity and collision go, so make sure you understand the current player controller before starting to tackle this issue. 

* **Animation Based Movement Functionality**
Currently the character walks because his code tells him that if I'm pressing "up" on whatever controller I'm using, he's supposed to interpolate between his current point to a new point based on his speed over time (it's called velocity look it up). The problem with that is we don't want the character sliding on the ground. The goal here is to figure out and apply methodology that absolutely his steps are based on his animation and adjusted with speed variables in some sort of animation tree, and not at all based on the speed variables (which would cause arbitrary sliding).

* **Bonus: Player Responsive Feedback**
Getting in as early as possible to show to the person controlling the player what their button presses do will give us more opportunity to tailor player experience. It will also make it fun for us as developers to play our own game. It's not polish, it's pzazz. Sound effects, graphic effects, anything to make it clear that the player has done something. We need to have discussions about that, and it will be both an art issue and a coding issue when those solutions do arise, so start thinking about ways your favorite games let you know what actions you are taking when you press a button. Think about what we can add to maintain our design pillars and draw the player further into the world. 


