**NEW DUE DATE: Nov. 20, Friday**

[Original e-mail from Professor Sullivan, Nov 9.](https://github.com/VacRom/operation-anti-matter/wiki/Simulation-Project-email/)

***

**Step 0: Ideas for simulations**

1. Brownian motion, motion of a "Ball" inside a box full of moving particles.
2. Lorentz attractor, forecasting the weather (may need to look into 3-D graphing and differential equations). Done! We can use this as a 'framework' for more complex simulations! I.e. fluid dynamics. We will need to research into some of the equations a bit; however. 
3. Langton's Ant, an ant that makes "seemingly" random on the ground.
4. Change of physical state for water molecules (if we want input we can change temperature using up down key?)
5. **Agario** - starts out as medium sized circle, increase in size by eating smaller circles while avoiding the bigger ones (this is more of a game than simulation but I thought it looked interesting), (also in the game I think the bigger circles can fire off a part of itself to eat the smaller ones but that's a little more complicated)
6. Existing games that we could try: Flood-it, flappy bird, Nibbles

We can build the engine of Agario as a simulation and then use that engine to build a game!

***

**Step One: Think about what parameters affect each ball**

state = (x, x', x'', y, y', y'', exist)
x = x-Position,
x' = x-Velocity
x'' = x-Acceleration
Same for y's.
Exist will tell if a ball exists (if not true, then do not show the ball on the screen and it cannot interact with other balls).

If two balls intersect one another then the larger ball will retain its momentum and ignore the other ball's. Note that because of floating points, a ball at position 10 may not intersect a ball at position 10. So we take the values as int(10) == int(10) (more about this later).

Relevant Equations:

Total F = 0

F = ma

F(from 'spherical drag') = -6*(pi)*(dynamic viscosity)*(radius of ball)*(velocity),

rewritten as: F(v) = -6pi*rho*R*v

Other kinematic equations.

use [this site](http://www.pygame.org/hifi.html) to learn more about what other people have done.

***



I'm not entirely sure how the python program draws the circle yet but should the initial state include radius? Since acceleration is proportional to radius can we just include a equation for it and have the initial state be (x, x', y, y', radius, exist)?
Then maybe we can have

If exist==true:

   Acceleration for x

   Acceleration for y

   If interact:

      if r1 > r2:

   else:

      exist == false

else:

   erase circle

***

Well, the F drag is proportional to the radius, but the total force should be dependent on other stuff. I guess we can exclude accelerations but it will be really useful in debugging and just checking the state of a particle at a given time easily (return state). Maybe we can do:

(x, x', x'', y, y', y'', size) where if size = 0 means exists = False and size > 0 means exists = True. I'll take a closer look at the game program to see how we can draw it.

***

I made a program that draws a circle in pygame. WASD controls and QE to shrink or grow the circle.


****
I also made a program (it draws multiple circles and moves) but it looks really different from the things we did in class because I used an online tutorial. There's no user input yet.

***

Added a new program that shows 100 circles moving in random directions, 'eating' smaller circles. 
Functionalities to add: 

1. Different colors. This will not be too hard. **DONE**

2. A pseudo-periodic "splitting" mechanic.

3. AI. Generate multiple AI such that they have different playstyles.

4. What does this simulate? Is there a real-world thing this simulates? We can easily transform this program into a Brownian Motion simulator (instead of 'eating' make the balls 'bounce').

Bugs:

1. The ball may get 'stuck' sometimes when it eats something and grows while off screen.

** Most important bug to fix right now: when there are many circles, the program runs very slowly. We need a way to remove an element of the list when the radius (state[n][4]) is zero. Also, we need to adjust the total number of circles over time and show that eventually we end up with only 1 circle **

***
AI ideas? I made the green ball move towards the "Center of mass" of the green points.

*** 
Presentations went fine! Some ideas we discussed:

1. Piechart/graphs. Not needed. The project is fine as is.

2. ??

***
So we were talking about game ideas?
Other than the mario and room one some other ideas are:

1. dodger (have things falling down and we use keyboard control avoid them)

2. bouncy ball (kind of like the opposite of dodge. Have a plate on the bottom of the screen and using it to prevent the ball from touching the floor)

3. Angry bird (we might have to figure out a way to measure the launch angle but it shouldn't be too bad?)

