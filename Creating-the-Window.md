# Creating the Window
In Part 1, we'll start with the basics - getting a Tkinter window up and running.

<img width="960" height="540" alt="Part 1 Image 1" src="https://github.com/user-attachments/assets/b4e529cb-5705-4da3-a1fe-a3f00188ff50" />

***

## Step 1 - Import Tkinter
The first thing we have to do is import the Tkinter library into the Python file. I've named this file **main.py** because it will be the main entry point for the game.

```
from tkinter import *
```

***

## Step 2 - Create Root Window Class
The next step is to create a class for the root window. It needs to inherit from Tkinter's Tk class.

```
class Root(Tk):
```

This means the Root class will inherit all the methods and attributes of the Tk class, giving us a working window with full Tkinter functionality.
To set up our window when the class is created, we need to define a constructor using ```__init__```.

```
class Root(Tk):
  def __init__(self):
    super().__init__()
```

* ```def __init__(self):``` is a special method that runs automatically when we create an instance of the Root class.
* ```super().__init__()``` calls the constructor of the parent class (Tk) so that our window behaves like a normal Tkinter window.

Inside of the ```__init__``` constructor we want to set the window's title and make the window full screen.

```
class Root(Tk):
  def __init__(self):
    super().__init__()
    self.title("Open World Game")
    self.state("zoomed")
```

***

## Step 3 - Run the Program
We only want the window to be initialized and displayed if the user runs main.py directly. In order to make that happen, we have to put the following down at the bottom of the file.

```
if __name __ == "__main__":
  root = Root()
  root.mainloop()
```

* ```if __name__ == "__main__":``` checks whether this file is being run directly instead of being imported into another file.
* If this is being run directly, Python creates a Root window and starts the main event loop with root.mainloop().
* Without the event loop, the window would open and immediately close. mainloop() keeps the window open and responsive.

***

## Full Code
Here is the complete code for **main.py**.

```
# Imports Tkinter
from tkinter import *

# Window Class
class Root(Tk):
  def __init__(self):
    super().__init__()
    # Titles Window
    self.title("Open World Game")
    
    # Makes Window Fullscreen
    self.state("zoomed")

# Starts program if main.py is run directly  
if __name__ == "__main__":
 root = Root()
 
 root.mainloop()
```

***

## Result
If you run the code, a full screen window for the game should be displayed.

<img width="960" height="540" alt="Part 1 Image 1" src="https://github.com/user-attachments/assets/e09c747f-539b-4b34-9eac-dd8b289ea281" />

***

## What's Next?
The next step in the tutorial is to create the start screen. We'll be making something similar to this:

<img width="960" height="540" alt="Part 1 Image 2" src="https://github.com/user-attachments/assets/b587017b-f84d-4ed5-86f2-0c63129fa3ef" />


[Part 2: Creating the Start Screen](https://github.com/BriannaLadson/Python-Tkinter-RPG/wiki/Creating-the-Start-Screen)
