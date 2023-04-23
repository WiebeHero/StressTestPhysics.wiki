# StressTestPhysics
This project is meant to stress test the physics engines inside of Unity and Godot, compare them with eachother and see which ones performs the best.
 
 
# How to go about, testing...

## What are you going to test?
 I am curious about how the inner workings of the physics systems work inside of Unity and Godot. And i want to stress test them all in custom physics simulations. I want to especially test this now due to Godot 4 introducing built in physics. This is a perfect oppurtunity to see where i should make a physics based game in.
 
## How will you determine there is a difference between the simulations?
This will be simply done by tracking the delta time between frames and recording them into a txt document. These findings will be put into a multitude of graphs.

## What kind of collisions are you testing?
Specifically, i am testing AABB collisions, both in Godot and Unity uses these systems to check collisions between other cubes. AABB collisions check if a certain points of AABB A overlaps with the other AABB B.

# The process
So what i first started doing was work out the plan to actually start recording these performance tests. How it is set up, is like this:
- Have a box in the middle.
- In this box, squares and spheres spawned.
- Create an animator that counts in physics.
- Create 2 different animation clips, 1 just moving the box, and 1 moving and rotating the box.
- Write code to easily tweak changes into the simulation.
- Write code to record the results in a txt file.
- Make graphs.
- Make the report.

This was my plan from the start, and so, i started with setting my testing enviroment in Unity, the engine i knew at the time. I decided to start with Unity due to the fact it is the engine i know the best. In the oncoming weeks, i would be working with Godot during my Personal Portfolio, from there on i would know enough about Godot to easily set up a testing enviroment like in Unity as well... Or so i thought, but we will get back to that.

I set up the setup in Unity quite easily, you can see this in the repository itself. And creating the same testing scenario was not that difficult either inside of Godot. The process was moving along quickly. On top of this, to reproduce the same enviroment, i removed the skybox inside of unity (Godot as a standard doesnt have one.)

# The testing, iteration 1.
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/Images/GodotSetup.png" width="400" style="float: left;">
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/Images/UnitySetup.png" width="400">

This is how both of my setups look like, now that i did everything i thought i needed to do, i started testing, and recording the results to a txt file. In total for my first testing iteration, i did a total of 18 tests. Here are some of the graphs:

## 1500x1500 Move and Rotate (Moving and rotating 1500 squares and 1500 spheres)
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/UnityResults/Old/1500x1500MoveAndRotate/1500x1500MoveAndRotate.png" width="800" style="float: left;">
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/GodotResults/Old/1500x1500MoveAndRotate/1500x1500MoveAndRotate.png" width="800">

## 1000x1000 Move and Rotate (Moving and rotating 1000 squares and 1000 spheres)
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/UnityResults/Old/1000x1000MoveAndRotate/1000x1000MoveAndRotate.png" width="800" style="float: left;">
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/GodotResults/Old/1000x1000MoveAndRotate/MoveAndRotate1000x1000.png" width="800">

However, going by the graphs and their description, you can already see the first problem. What the heck? Why, if we increase the object amount, doesn't godot even give a change? With this, i knew my testing data was invalid. So i went back to the drawing board to see what issues there were.

# Issues iteration 1
I first of all, decided to do more research into the subject. And looked on YouTube if someone had done something similar, and someone had. Where i found this testing session:
[The testing session, in question.](https://www.youtube.com/watch?v=GPgkW0h4r1k)

The individual in this video was talking about something called 'Physics frames' and i had no clue what he was talking about, so i did research to find out what it even meant. It is a variable you can set in both engines to dictate how many times a physics calculation should be performed in 1 second. Hence the name 'Physics Frames'. However, those were not the only issues. There were many other settings that could use changing to make the testing scenario's as accurate as possible with each other, these settings include:
- Solver Iterations: This dictates the accuracy of collisions, the higher the value, the more accurate the collisions will be, but the higher the cost for CPU power
- Time before sleep: Dictates when an object can 'fall asleep' after not moving for a certain timeframe.

After changing these settings in my project, i thought that i could start again, with my simulations. But then disaster struck, once more.

# The testing, iteration 2.
After i had performed my testing for iteration 2, on a smaller sample size, i noticed something wrong in the Godot scene when taking a closer look, i could not find ANY spheres inside of the box? How could this be? I decided to say that my testing results, AGAIN, were invalid and went off to investigate. I went ahead to increase the Mesh size of the sphere so i could properly see what was going on. I was met, with this, accursed scene:
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/Images/BallsFlying.gif" width="800">

## The rant
For some weird reason, the spheres were flying out of the box, i thought this to be a quick fix, but how wrong i was... I slaved away an ENTIRE day trying to keep these god damn balls INSIDE this god DAMN BOX. I tried turning on Continues Collision Detection, i tried upping the solver iterations for more accurate collisions, i even tried COMPLETELY rewiring the scene with AnimatableStaticBody's to see if THAT would fix the issue (In godot these nodes are used for static objects like doors to be animated) but no, anything i tried myself did not work. I then went to google, surely i wasn't the only guy with this problem? But alas, no results found on our dear friend, Google. At this point i was beyond myself, it was at the end of the day and i was just TIRED. But eureka! I was in the Godot discord, and i promptly sent a message in the question channels to see if anyone knew what was going on. I WAS PROMPTLY IGNORED! THE MISERY i felt at that time, i cannot describe, but alas, this subject needed to be finished and i made the call to remove spheres, out of both simulations (Yeah, this only happened to spheres, not to cubes in Godot).

## Even more issues
After that entire rant and fiasco of something else, i decided to go ahead, and keep going, but after another testing session WITHOUT the spheres, i saw that even the DELTA TIME was wrong. I saw frames moving by like a slideshow, (1 FPS) while the console was happily anouncing that the DELTA TIME, in both engines, was 0.13. I later, meaning while writing this report, was probably caused by my incompetence since i put a maximum timestep on both engines. But this was also to just prevent me slaving away hours for the simulations to be finished. So, i made my own system that recorded the milliseconds between each Update() call. Which, after multiple tests, provided me with accurate data.

# The testing, iteration 3.
After all of this, i could finally start with my tests. I performed the simulations with the appriopiate settings of just regurarly moving the box, Moving and rotating the box, with either 1000, 2000, or 3000 squares inside. I put them all into graphs and the testing results are down below:

### 1000x1000 Move
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/Graphs/Definitive/1000x1000Move.png">

### 2000x2000 Move
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/Graphs/Definitive/2000x2000Move.png">

### 3000x3000 Move
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/Graphs/Definitive/3000x3000Move.png">

### 1000x1000 Move and rotate
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/Graphs/Definitive/1000x1000MoveAndRotate.png">

### 2000x2000 Move
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/Graphs/Definitive/2000x2000MoveAndRotate.png">

### 3000x3000 Move
<img src="https://github.com/WiebeHero/StressTestPhysics/blob/main/Graphs/Definitive/3000x3000MoveAndRotate.png">

# Analysis and Conclusion
So Unity comes out on top a 100% when it comes to their collision based systems, Godot just seems to have to many issues/unoptimized physics systems in their default node based setup. From the results you can also see that godot just in general has LARGE lagspikes, while in Unity these are kept at a minimal. Unity's collision system is more stable, while Godots physics system is irratic and unpredictable, despite there being a limit on the physic ticks. From the results, it is clear that Unity is the best engine the performs with the collision system.