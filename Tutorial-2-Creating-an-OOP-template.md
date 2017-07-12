## Overview
We are now going to restructure the template from the previous tutorial and make it object-oriented. What this means is rather than add the code line-by-line in a single module we are going to divide it into _methods_ and _classes_. The earlier structure was fine for our template and would be fine for a small project with minimal amounts of code. However this project will become quite lengthy by the end of the tutorials. It therefore it makes sense to take steps now to make the code cleaner, more efficient. We will make further changes to the structure of the code (a process known as 'refactoring'), as required, as we progress.

## Step 1 
Cut all of the code out of main and paste it into a separate _.txt_ file, it makes what we need to do in this tutorial a little bit more straightforward. Create a new python file called `game.py`. This is the file that we'll be working with through most of this tutorial.   
  
## Step 2 
Cut all of the code except the imports, and paste it into a separate text file. It would be advisable to have this new code file visible for the preceding steps as they mostly involved cutting and pasting code blocks into their respective modules and/or methods (which we need to create).  
  
## Step 3 
In the _game.py_ file, type the following code to create our `game` class:
    
```
class Game:
```
  	
## Step 4
Inside the 'Game' class (hit tab to indent the cursor if it doesn't automatically indent when you tool a new line), define the following method structure:  
  
```  
	def __init__(self):  
		""" the object constructor - to initialise the object (the game window is our object) """  
		pass  
  	  	
	def init_start_game(self):  
		""" initialises the game window """  
		pass  
  		
	def new_game(self):  
		""" initialise the variables for a new game """  
		pass  
		
	def run(self):  
		""" Defines the overall game loop """  
		pass  
		
	def events(self):  
		""" process events in the game loop """  
		pass  
	
	def update(self):  
		""" update the game loop """  
		pass  
				
	def draw(self):  
		""" draw objects in the game loop """  
		pass  
		
	def show_start_screen(self):  
		""" splash/start screen """  
		pass  
		
	def show_go_screen(self):  
		""" game over screen """  
		pass  
		
	def close(self):  
		""" shut everything down """  
		pass  
```
    			
We will now start to populate these new methods with the code we previously created: 
  
## Step 5
The method we are going to populate first is the _initialiser_ method (`def __init__(self)`). The _initialiser_ --other programming languages have _constructors_, __init__ is similar to those and therefore-- is required to actually be able to create the object we have defined. When the actual _object_ is created (derived from the class) the first parameter which needs to be passed is the actual _instance_ of the object.  The `_init_` method is required for this to be able to happen. 

So, in order to initialise this object we need to define the `def __init__(self)` method with all of the initialisation properties we defined near the top of the previous template:  
  
* We need to intialise pygame and any subsystem we require (i.e. the sound mixer)
* We need to create the window (with a caption)
* We need to create the _clock_
* We need to define a variable that will be used to control the game loop execution  
  
(REMEMBER! Don't forget to remove the `pass` statement. This was _only_ used to allow the interpreter to ignore the method until the time came that we could give them actual code.)
  
At this point, the `__init__` method should look like this:  
  
```
def __init__(self):
	pygame.init()
	pygame.mixer.init()
	window = pygame.display.set_mode((WIDTH, HEIGHT))
	pygame.display.set_caption("GAME TITLE")
	clock = pygame.time.Clock()
	is_done = False
```  
  
So far, so good, but we're not finished here yet! We're now dealing with _classes_ and _objects_, so now we need to be aware of the fact that when we create an _object_, we are creating an _instance_ of the class. 
  
This is where the `self` keyword comes in to play. You will have noticed by now that each method we created in this class, has this `self` keyword passed as the first parameter. `self` is quite simply an instance identifier. The use of self makes it easier to distinguish between instance attributes (and methods) from local variables.
  
This will make more sense later once we actually begin to create object instances, but for now all you need to understand is that when we define variables inside a _class_, they become _class variables_ and will need to be defined as instance attributes (unless they are only intended to be local variables).  
  
To do this we simply prefix all class variables with `self.`:  
  
The `__init__` method should now look like this:  
  
```
def __init__(self):
	pygame.init()
	pygame.mixer.init()
	self.window = pygame.display.set_mode((WIDTH, HEIGHT))
	pygame.display.set_caption("GAME TITLE")
	self.clock = pygame.time.Clock()
	self.is_done = False
```  
  
## Step 6
Next up we'll define the `run` method. The `run` method is quite simply our _game loop_, this method will run until the loop breaks. However, what you'll come to notice is that this method does very little more than act as holder for other function calls which actually do the heavy lifting and uses a loop to control that execution.  
  
So, the first thing we need to do is define the loop:  
  
```
while not self.is_done:
```  
  
Inside the loop we will essentially outline the order of execution of the entire program:  
  
```
	""" PROCESSES / LOGIC """
	self.clock.tick(settings.FPS)
	
	""" EVENTS """
	self.events()
	
	""" UPDATES """
	self.update()
	
	""" DRAW/RENDER """
	self.draw()
```  
  
That's our _game loop_, when the game runs through all general processes whilst checking for any events (player input etc.), update any changes and then draw those updates to the window.  
  
### Challenge
* Copy and paste the appropriate pieces of code from the previous template into the relevant methods: `events()`, `draw()` and `close()`.  
* Remember to add the `self.` prefix to any _instance variables_ but **not** local variables (variables which only exist temporarily inside a single method).  
* You won't have _any_ code for the `update` method just yet.  
  
## Step 7
These newly populated methods should now look like this (PLEASE don't look at the following until you've attempted the challenge! You won't learn anything if you rely soley on being told what to do!):  
  
```
def events(self):
	""" process events in the game loop """
	# check for player input by polling for events
	for event in pygame.event.get():
		# check for the player closing the window (via the x button)
		if event.type == pygame.QUIT:
			# break out of the loop
			self.is_done = True
			
def update(self):
	""" update the game loop """
	pass
	
def draw(self):
	""" draw objects in the game loop """
	self.window.fill(Black)
...

def close(self):
	""" shut everything down """
	pygame.quit()
	sys.exit()
```  
  
OK, so we should have everything here now needed to create the actual window once again. The only thing left to do is to define a way for the system to get access to the game loop. This is where the `init_start_game` and `new_game` methods come into play. We'll define them as follows:  
  
```
def init_start_game(self):
	""" starts the initial game """
	self.show_start_screen()
	while not self.is_done:
		self.new_game()
		self.show_go_screen()
		
	self. close()
	
def new_game(self):
	""" initialise the variables for a new game and re-run the game loop """
	self.run()
```  
  
## Step 8
The last thing we need to do is create an access point to the game. This is a really simple script whereby we create an instance of the game _object_ and then call `init_start_game` method to kick-start the game. In _main.py_, add the following code:  
  
```
# we only need to import the game module here
from game import Game 

if __name__ == "__main__": # this is just a standard fail-safe in case we were using an external module
	g = Game() # create an instance of the game object
	g.init_start_game()
```

## Finished
Run the program and you should get a brand-spanking new window with your snazzy caption!