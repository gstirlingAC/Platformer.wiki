## Step 1
Type the following code to import the modules we need to be able to access:  
```
import pygame, sys, random
```  

If we cannot access these modules, then the libraries contained within them will be off-limits to us.  

For now all we require is:

* _pygame_ - for the pygame modules which will allow us to draw to the screen, add and use sounds and control our player with different types of input systems i.e. keyboard/mouse, game pad, joystick etc.
* _sys_ - we only really need this to be able to access the 'exit' function which will properly allow us to shut our program down.
* _random_ - we are going to want to use random values later on in these tutorials e.g. platform spawning.

## Step 2 
Create references to some _constant_ values that we will likely reuse throughout the project:  
```
WIDTH = 360  
HEIGHT = 480  
FPS = 30
```

## Step 3
In order for the game to be able to use any of the _pygame_ library modules, we first need to initialise it:  
```
pygame.init()
```  
  
I expect we will also be adding sound to this at some point, therefore we should initialise the _pygame_ _sound_ _mixer_:  
```
pygame.mixer.init()
```  

## Step 4
We will create a reference to and create a window on which we can actually _see_ and _interact_ with the game:  
```
window = pygame.display.set_mode((WIDTH, HEIGHT))
```  
  
We can also add a caption to the top of this window (in the header bar):  
```
pygame.display.set_caption("Game Title")
```

## Step 5
In order to be able to control the running speed of the game (frame rate), we need to create a _clock_ to keep track of this for us:  
```
clock = pygame.time.Clock()
```

## Step 6
We now need to define the _game loop_. The _game loop_ is actually where the meat of the game lies.  It is essentially an infinite loop (which in any other area of software development, is a big no-no, but essential for game developers), which we need to force to break, typically when the player quits the game. All of the logic and events are handled in the _game loop_ along with all the _drawing_ and _rendering_ needed which is updated every frame.   
  
A typical game loop executes in roughly this order:  

* Processes - update speed, key presses, mouse presses etc.
* Update - apply any changes made between frames
* Draw/Render - draw the updates between each frame  
  
To create our _game loop_ we need to do the following:  
  
1. We create a boolean variable (true or false) to track whether the game is to be exited:  
   
```
is_done = False
```  
  
2. We then create a _while_ loop and use the variable we just created as the condition for the loop to execute:  
  
```
while not is_done:
```  
  
3. Inside the loop we define the particulars of what should happen while the loop is running:
    
```
    ###### PROCESSES / LOGIC ######  
    clock.tick(FPS)  # Limit the running of the game to the defined frames-per-second (fps)  
  
    # check for player inputs  
    for event in pygame.event.get():  # poll for ANY event  
        if event.type == pygame.QUIT:  # check for the player closing the window (via the x button)  
            is_done = True  # break out of the loop  
  
    ###### UPDATES ######
  
    ###### DRAW/RENDER ######  
    window.fill(Black)  # this is the same as window.fill(0, 0, 0)  
    pygame.display.flip()  # *AFTER* drawing everything, flip the display  
```
  
## Step 7
As you can see from the `window.fill(Black)` line of code, we've put the name of colour in there, but right now that doesn't mean anything. _Black_ in a form which python will understand would look like `(0, 0, 0)`, we need to create a variable _black_ first, if we are to use it. While we're doing that we might as well add a few more useful colours in as well. If we go back to the top of the file, just below the constants we defined, we are going to add the following variables:  
  
```
White = (255, 255, 255)
Black = (0, 0, 0)
Red = (255, 0, 0)
Green = (0, 255, 0)
Blue = (0, 0, 255)
```

## Step 8
We've pretty much got this skeleton complete. All that is left to do is shut everything down and close the program:  
  
```
pygame.quit()  # shut down pygame
sys.exit()  # shut down the game
```
  
Beware your indentation here. These two lines of code should be in-line with the _while_ signature (`while not is_done:) `
  
## Finished
If you _run_ the program now, a window should appear, with a caption. You should be able to close the window by clicking on the _x_ on the top-right corner of the window.
  