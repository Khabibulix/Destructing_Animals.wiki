# Platformer Phase 15/08

I'm currently working on the collision. I want to check if the player is hitting a brick.

![Sans titre](https://user-images.githubusercontent.com/80721211/184653400-645f05cf-4617-4c36-a1a8-6bfa5cdab526.png)

Left side and right side are currently working. My conditions are not too precise, but, the behaviour is getting close to a real game. I'm encountering problems for up side, because, the player needs to stay on the brick, the bricks needs to move with the player above, which is hard. My conditions are good, but the solution i found is to fix the gameheight to the brick_height, so, my player is stuck above the imaginary line of the brick.

These solution is quite artificial, i'll find a way to fix it. On my gif, we can see: collision precision problem while jumping and, most obvious, why my solution is shitty.

![Game to name - Mozilla Firefox 2022-08-15 16-24-45](https://user-images.githubusercontent.com/80721211/184654636-c9e57533-0585-4774-93ec-fcc34ed95afb.gif)

