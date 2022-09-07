# Platformer Phase 15/08

I'm currently working on the collision. I want to check if the player is hitting a brick.

### Cut the problem in subproblems
![Sans titre](https://user-images.githubusercontent.com/80721211/184653400-645f05cf-4617-4c36-a1a8-6bfa5cdab526.png)

Left side and right side are currently working. My conditions are not too precise, but, the behaviour is getting close to a real game. I'm encountering problems for up side, because, the player needs to stay on the brick, the bricks needs to move with the player above, which is hard. My conditions are good, but the solution i found is to fix the gameheight to the brick_height, so, my player is stuck above the imaginary line of the brick.

These solution is quite artificial, i'll find a way to fix it. On my gif, we can see: collision precision problem while jumping and, most obvious, why my solution is shitty.

### Obvious problem
![Game to name - Mozilla Firefox 2022-08-15 16-24-45](https://user-images.githubusercontent.com/80721211/184654636-c9e57533-0585-4774-93ec-fcc34ed95afb.gif)

# Platformer Phase 24/08

Pitchumi found a working solution for collision on top side of the brick, we shall not move the player in <em> hard code </em>, instead, we are changin the way he is falling, using the velocity.

### Working code
![Sans titre](https://user-images.githubusercontent.com/80721211/186471475-6b146a5c-f5d1-417d-8626-ad19621ff503.png)

I'll work on the problem with that solution, i'll try to fix the collision without <em> hardcoding </em> the player coordinates. In myhead i'm thinking like this, to split the problem. The player should be jumping, the player should be just below the brick and the player should fall immediatly. We want the illusion that the player is bouncing downward the brick. The problem is solved using the power of the <strong>gravity</strong>. However, my conditions are overloading and sometimes, the player is obviously at the down side but the condition for right side is activating. I'll fix that, now or in the future.

### My step of today
![Game to name — Mozilla Firefox 2022-08-24 18-32-52](https://user-images.githubusercontent.com/80721211/186474151-5249a95d-f1fc-41af-88df-ca1850d0ed27.gif)


# Platformer Phase 25/08

Collision is now fixed, all sides are correct. I want to work on my inputs that feel a little rusty. Here is a little schema of the inputs that we currently have.
### Subproblem
![Sans titre](https://user-images.githubusercontent.com/80721211/186669068-7068a2f0-9115-47e1-a1b4-e45d1de8614d.png)

That solution has his pro and cons, for example, we are not directly modifying the player coordinates, we are modifying his speed, you can see the code below.
### What we are doing for inputs
![Sans titre](https://user-images.githubusercontent.com/80721211/186669618-9d13ca7a-c4a5-4692-99f1-187ce5a975bb.png)

But with that solution we can't jump while going right, which we are used to in games. We want, if two keys are pressed at the same time, to deal with that. Issue fixed.

### Easiest pattern behaviour is correct
![Game to name — Mozilla Firefox 2022-08-25 15-42-35](https://user-images.githubusercontent.com/80721211/186682202-7b0a41c7-3b33-464d-843d-8447ef886787.gif)

We can see that there are some displaying bugs, the viewing distance is fucked up, but my pattern is scrolling and displaying. I have some more complex patterns in mind, this one, for example and here is how i will do.
### Process
![Sans titre](https://user-images.githubusercontent.com/80721211/186685168-21213510-97f0-43c4-8ecf-eae272012ec9.png)
<br>

# Platformer Phase 03/09

### Problems, again.
I was happy about my collision, but i can see now that there is problems (again), I fixed the bottom collision, in fact my player could'nt jump if he was under a brick. It was pretty funny to see, but not professionnal at all. Here is my solution for this problem, it's working, i tested it under differents positions:
![Sans titre](https://user-images.githubusercontent.com/80721211/188268929-bc089fdd-2e7b-48c8-ad16-1a0958099935.png)

### Bugs 2, the return
I was testing random spawning for my bricks, and i saw that there is a really obvious collision problem.
![Game to name — Mozilla Firefox 2022-09-03 13-38-49](https://user-images.githubusercontent.com/80721211/188269022-7e645e86-009a-4f84-88f3-315420436514.gif) <br>
We can detect two problems: 
<ol>
<li> The player is caught by the brick and as the speed of the brick is greater than player's, i think that's why the player is getting pushed</li>
<li> The player is getting crushed when coming at the left side of the screen without being spawned back</li>
</ol>
I'll need to fix the code inside the left collision case and add a feature to make the player come back into the field. I found a solution for the collision, my code was in a <strong>forEach</strong> loop which cannot be exited. So i converted it in a <strong>for of</strong> loop and i add breakpoints to exit the loop after that precise set of instructions. The result is a little bit catchy, i like it. So, my player cannot be stuck anymore. BUT, there is a strange behaviour when the player is between two close bricks, it is "grabbed" between them... I'll move on to the teleporting feature if the player is too close of the left border.


# Platformer Phase 07/09

I'm currently on the collectables. I have assets for each one, with a different color. I'll display it with a random color and a random position and if the player touch it, we'll make it disappear. This is my original logic. I manage to do it, i have a spawning of random color gems, i'll need to do two things right after that:
<ol>
<li>Make a collision detection for each gem, the logic will be the same as bricks</li>
<li>Handle score and add new variables to check which color was the gem touched</li>
</ol>

![Game to name — Mozilla Firefox 2022-09-07 14-04-37](https://user-images.githubusercontent.com/80721211/188874704-0d226cab-8c3d-4ca6-9385-c97a11cb95a2.gif)

The behaviour of my gems is correct, the "score" is incrementing without errors and is ready for fighter page, i'll stop here for this phase.

Todo:
<ul>
<li>[] Adding time contraint</li>
<li>[] Make brick collision better</li>
</ul>
