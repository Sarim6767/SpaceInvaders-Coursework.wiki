Welcome to the SpaceInvaders-Coursework wiki!

Space Invaders – Option 2

Project overview

This project is on the space invaders second option of my coursework. I am working individually, focusing on the defender, continuous shooting, collision detection, player lives and respawning, aspects of the game.

I have used python, with pygame, within visual studio code.

All of the game, and the functionality of it to work within one file, with them all also being in sepererate groups, so I can easily work on them and change them, and focus on them, without confusion, to keep it organised.

main.py: Main game loop and keyboard input.

settings.py: Colours, speeds, dimensions and timers.

ship.py: Spaceship design, movement, lives and respawning.

shooting.py: Continuous shooting, bullet management and collision detection.


designs and Problem solving included;

naming colours, to help with convusion, using rgb constants

binary patterns to create spaceship design, using 0's and 1's 

A continuous shooting pattern, to allow space between shots, so that it is more like an actual game, rather than one frame, so it is just a beam, rather they are shots.

Colision detection, like colliding with test subjects, losing lives, hit boxes.

And will respawn after a life has been taken, or resets the game, once all lives are gone.

AI acknowledgements,

chat gpt was used to assist, in knowledge, and guidance, for the coursework as whole


Testing

Testing and supporting evidence are documented in the GitHub Issues section:

Issue #1: Continuous shooting and bullet cooldown.

Issue #2: Colour confusion and readability.

Issue #3: Bullet collision detection.

Issue #4: Player lives and respawning.

Scope and limitations

I had stationary test subjects, to show the shooting does work, as I am doing it individually, trying to complete my option, I had to show that with those. So the game is not finished, but I finished my option, that felt comfortable.


Running the game

Install Pygame:

python3 -m pip install pygame

Run the game:

python3 main.py

Controls:

Left and right arrows: Movement.

Spacebar: Continuous shooting.

T: Generate an incoming test bullet.

R: Restart.