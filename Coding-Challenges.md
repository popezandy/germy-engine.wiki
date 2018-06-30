This page is specifically dedicated to singling out important coding challenges in the upcoming sprint. There are a handful of coding tasks which need to be completed in order to bring our game into a demo-state.

# Coding Resources

**General Unity Coding**

[Gamer to Game Developer series](https://www.youtube.com/watch?v=lRzDyY5G0uY&list=PLwyZdDTyvucwjwqucleVQB7U12H2JPvg5)
If you're completely new to Unity and want to hop into coding for us, watch 2 hours worht of these *very short* videos a day for about a week. At that point, you should be pretty ready to start problem solving at Zandy level. (I'm really not kidding.)

**Design Patterns and Architecture**

[Game Programming Patterns](http://www.habrador.com/tutorials/programming-patterns/)
Honestly this should be required knowledge for anyone doing coding on this game or any game. Programming patterns are tough to get into, but they make difficult answers instantly simplified. They help keep code clean and organized.

[General Program Design Patterns](https://www.oodesign.com/)
If you're tackling a bunch of problems that could be solved similarly, it's nice to have abstracted ideas about how to go about doing that. OODesign is a really good resource if you've got the time, and the investment will pay off.

[Model View Component Pattern](https://www.toptal.com/unity-unity3d/unity-with-mvc-how-to-level-up-your-game-development)
Model View Component patterning is one common step to organizing code for games. It ensures modular design, so that changing one thing doesn't fuck everything else up. Making interdependent code means making code that WILL break at some point, so this is a good thing to look into.

[Unity Best Practices](https://unity3d.com/learn/tutorials/s/best-practices)
Unity's Best Practices documentation is full of a lot of words to live by as Unity developers. Knowing industry and engine standard stuff means that you know what your limitations are, what you can do to optimize, there's a ton of good information here. 


I'll put more resources in this section if you guys request it. Note I've also put a resources section in each major coding challenge area to try to make sure you know the basics of any problem before we tackle it. That doesn't mean that those resources are the best on the subject, or even that they'll help us tackle the particular problem posed. I have little to no idea what I'm doing, so always be on the lookout for better ideas than mine!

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

# Germy Jack

Germy Jack is the primary foe of the game, although not technically the antagonist (if you want to be writer-pretentious). His job is to watch diligently over the calves which produce cures to diseases, and to stop anyone from stealing them. As such, his necessary AI is the most important AI in the game. He will be the character that players most interact with, it's important that those interactions be memorable, dynamic, and exist on a spectrum from easy to completely terrifying. Some important resources for tackling this sort of coding challenge-

## Resources

[Unity "AI Navigation Mesh" documentation](https://docs.unity3d.com/Manual/nav-BuildingNavMesh.html)
You need to research navigation meshes and how to use them to be of help here, and in any other AI based problem we tackle. Unity Nav Meshes are so so so useful in tackling AI issues and they are a must know for anyone using Unity, so don't start on this shit without that shit. 

[Making Finite State Machines](https://www.youtube.com/watch?v=PaLD1t-kIwM)
If for some reason you don't know what a finite state machine is, then this video might be a little bit beyond you, but if you give yourself a chance you'll probably learn both what a finite state machine is and how to use it watching this video. This is how we'll dictate decision logic to our AI. There are a million ways people do this, so we need to find something optimal for our needs. As much as you want to learn about FSM's and how they can be designed and utilized in Unity, you should go ahead and do so. The more that we know about this topic, the more we will benefit not only in this game, but any future project, and less slip-ups here means WAY less bugs later. AI can also severely limit memory bottle necks and fuck up organizational patterns for our project, so I really want anyone coding on the AI to understand stuff like this.

[Game Programming Patterns](http://www.habrador.com/tutorials/programming-patterns/)
I know this link is in here twice but seriously organization is SO SO SO important with these AI PLEASE check this link out even for a bit!

## Germy Jack Coding Challenges

* **Modular, Boolean Based Attributes**
Ideally, I want Jack and all of our Enemy characters to work from a few specific characteristics. Every character has a set of senses based on what kind of character they are. Germy has a Field of View and a Field of Hearing. Another character might have an FOV, FOH, a Field of Smell, they might have a Check Identification, they may or may not be Germs, etc. All of those booleans (hasFOV, hasFOH, hasFOS, canCheckID, isGerm) should probably be listed in one script, and each enemy behavior script should just turn those on or off depending on the particular type of enemy. That way, each character doesn't need a bunch of separate behavior scripts, they are all controlled by a single AI controller, which reduces clutter and overhead. 

* **Finite State Machine Behavior With Perimeter Instruction**
I'll be honest, making a finite state machine for our boy Germy is something that is taking me way too long. I've been working it out on paper and there are things I know I can do, but for instance I want to be able to use markers to decide where in the current level he is allowed to make certain decisions. If he's in the field protecting calves, he'll chase you until he loses site of you and stops hearing you. That's the current state of chase, but what we need is for him to chase you until you are both OUT OF HIS FIELD and OUT OF SIGHT AND SOUND. I'm working on ways to make laying out those areas in the actual world possible, and also to make it intuitive for us when we're designing levels. Surely it will be some sort of perimeter system prefab but I'm just not finding a ton of information about that.

[[/images/GermyDetectionBreakdown.png|]]
This is a sort of diagram I've made regarding Germy's class information 

* **Applying a Navigation Mesh to Germy**
Using Navigation Mesh will make controlling Germy just about the easiest thing on this whole planet. We need to know how to best approach making Germy a NavMeshAgent while still retaining his other functions

* **Finite State Behavior**
Germy's regular finite state behavior isn't figured out entirely yet, and it will require some discussion and debate before we can implement it. The actual coding part shouldn't take more than a few hours, but designing the system right in the first place is absolutely key. Ask me for more information about how Germy should behave. 

# This Page is Unfinished

There are a few other coding issues that we need to work out but I don't have the time to put them all here. They are mentioned in the current tasks page (if anything says the word "coding" next to it, yeah, we need to code it). I'll now briefly mention what coding tasks remains to be expounded upon here. 

* Cure Calf Lures
* F.R.O.G. (ask me about this)
* Mad Doctor's Rocket Shoes
* Win Condition Area
* Win Condition Logic
* Advanced Puzzle Elements
* Cure Calf AI
* Secondary Danger Mechanics (fall death, water death, whatever)
* Menus
* Save/Load
* Scene Manager
* Falling Boulder
* Demo Level stuff we haven't worked out yet

Thanks for your interest in helping the coding portion of this game, it's a lot to handle by one's self. 
