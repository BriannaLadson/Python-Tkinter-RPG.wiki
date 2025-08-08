# Creating the Start Screen
We’re going to continue developing our Tkinter 2D open world game by adding a Start Screen.

![Part 2](https://github.com/user-attachments/assets/adc22362-c9af-439c-be34-1cd28627ae4b)

***

## Step 1 - Create a screens.py File
So far, we only have a main.py file. In the same directory create a screens.py file. This is where the code for all of the game’s screens will be typed.

<img width="1366" height="768" alt="Screenshot (371)" src="https://github.com/user-attachments/assets/972ce638-f2fb-4a4a-951c-c93f42baa827" />

***

## Step 2 - Import Tkinter
We will be using the tkinter library in this file also along with ttk for themed widgets. Add the following to the top of the file:

```
from tkinter import *
from tkinter import ttk
```

With these imports we’ll have access to all of tkinter’s base widgets as well as the themed widget set from ttk.

***

## Step 3 - Create Screen Class
Now we’re going to create a custom Screen class that all of the other screens in our game will inherit from.

The Screen class itself will inherit from Tkinter’s ttk.Frame class, which is a container widget used to hold other widgets.

```
class Screen(ttk.Frame):
```

Inside the class, we define an ```__init__``` method that takes in the root window as a parameter. This root is the main application window (an instance of Tk).

```
class Screen(ttk.Frame):
  def __init__(self, root):
    super().__init__(root)
    self.root = root
```

* ```super().__init__(root)``` initializes the ttk.Frame and attaches it to the root window.
* self.root = root stores the root window so we can reference it later (like when switching between screens).

All of our future screen classes (like the Start Screen, Play Screen, etc.) will inherit from this Screen class.

***

## Step 4 - Creating the Start Screen
Now we can create the StartScreen class. This screen will be the first thing players see when they launch the game.

It inherits from the Screen class we just created:

```
class StartScreen(Screen):
  def __init__(self, root):
    super().__init__(root)
```
We pass in the root window and call ```super().__init__(root)``` to initialize the parent Screen class.

***

### Step 4.1 - Creating the Title Label
<img width="1366" height="768" alt="Screenshot (373)" src="https://github.com/user-attachments/assets/8a22bc42-a513-4d29-81d6-1ea7637411d7" />

Now let’s add some widgets to the screen — starting with the title.

We’ll create a ttk.Label widget to display the title text. We pass in self as the parent so that the label appears on the StartScreen.

```
title_lbl = ttk.Label(self, text="Open World Game")
```

This creates a label that says “Open World Game”.

Next, we display the label on the screen using .pack() method. We also add a pady=10 option to create vertical spacing — 10 pixels of space above and below the label.

```
title_lbl.pack(pady=10)
```

This gives us a clean visual separation between the title and the other widgets we’ll add later.

***

### Step 4.2 - Creating the Options Frame
Now we’ll create a ttk.Frame widget to hold the buttons. This keeps the layout clean by grouping the buttons together inside their own container.

We start by initializing the frame and passing in self so it gets placed on the StartScreen.

```
options_fr = ttk.Frame(self)
```

Then we display it using the .pack() method.

```
options_fr.pack()
```

***

### Step 4.3 - Creating the New Game Button
<img width="1366" height="768" alt="Screenshot (374)" src="https://github.com/user-attachments/assets/72e84bf9-bfdd-434a-9f84-6044e6cccff1" />

Next, we’ll create a ttk.Button to serve as the New Game button.

We’ll place it inside the options_fr frame and set its label text to “New Game”.

```
new_game_btn = ttk.Button(options_fr, text="New Game")
new_game_btn.pack(side="left")
```

Here we’ve added the option side=”left” to .pack(). This tells Tkinter to place the button to the left side of the frame. When we add more buttons, they will appear next to each other horizontally instead of stacking vertically.

***

### Step 4.4 - Creating the Load Game Button
<img width="1366" height="768" alt="Screenshot (375)" src="https://github.com/user-attachments/assets/eba3c82c-f423-412c-98ea-f0f1cdb4ca04" />

We’ll repeat the same process to create a Load Game button, placing it in the options_fr frame to the right of the New Game button.

```
load_game_btn = ttk.Button(options_fr, text="Load Game")
load_game_btn.pack(side="left", padx=10)
```

Here we’ve added padx=10 to give the button 10 pixels horizontal spacing on both sides, ensuring it doesn’t sit directly against the New Game button.

***

### Step 4.5 - Creating the Exit Button
<img width="1366" height="768" alt="Screenshot (376)" src="https://github.com/user-attachments/assets/7c4e744b-d110-4422-94b7-cfa933f0520b" />

Lastly, we’ll create the Exit button. This one will go in the same options_fr frame as the other two buttons so that all three are aligned in a single row.

We’ll set its command option to root.destroy, which closes the window and ends the program when clicked.

```
exit_btn = ttk.Button(options_fr, text="Exit", command=root.destroy)
exit_btn.pack()
```

With this button added, our Start Screen now has:

* New Game button (no functionality yet)
* Load Game button (no functionality yet)
* Exit button (closes the game)

***

## Step 5 - Importing screens.py
Before we can use out StartScreen class, we need to import it.

In main.py, add this line below your tkinter import.

```
import screens
```

This lets us access everything inside screens.py, including our StartScreen class.

***

## Step 6 - Display the Start Screen
Now we can create and display the Start Screen when the program runs.

In the ```if __name__ == “__main__”:``` section of main.py, create a StartScreen object and pack it so it fills the window.

```
root.start_screen = screens.StartScreen(root)
root.start_screen.pack(fill=BOTH, expand=1)
```

* screens.StartScreen(root) creates the Start Screen and passes it the root window.
* .pack(fill=BOTH, expand=1) makes it stretch to fill the entire window.

When you run main.py, the Start Screen should now appear.

***
## Full Code
Here is the complete code for screens.py.

```
from tkinter import *
from tkinter import ttk

class Screen(ttk.Frame):
 def __init__(self, root):
  super().__init__(root)
  
  self.root = root
  
class StartScreen(Screen):
 def __init__(self, root):
  super().__init__(root)
  
  #Title
  title_lbl = ttk.Label(self, text="Open World Game")
  title_lbl.pack(pady=10)
  
  #Options
  options_fr = ttk.Frame(self)
  options_fr.pack()
  
  #New Game
  new_game_btn = ttk.Button(options_fr, text="New Game")
  new_game_btn.pack(side="left")
  
  load_game_btn = ttk.Button(options_fr, text="Load Game")
  load_game_btn.pack(side="left", padx=10)
  
  exit_btn = ttk.Button(options_fr, text="Exit", command=root.destroy)
  exit_btn.pack()
```

Here is the complete code for main.py.

```
from tkinter import *

import screens

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.title("Open World Game")
  self.state("zoomed")
  
if __name__ == "__main__":
 root = Root()
 
 root.start_screen = screens.StartScreen(root)
 root.start_screen.pack(fill=BOTH, expand=1)
 
 root.mainloop()
```

***

## Result
If you run the code, the first thing you should see is the Start Screen. You should also be able to close the window by clicking on the Exit button.

***

## What's Next?
<img width="1366" height="768" alt="Screenshot (377)" src="https://github.com/user-attachments/assets/32bd1d5a-5345-4a96-a5fe-8709af4039a7" />


In the next tutorial, we’re going to allow the player to create a new save file and give them the option to overwrite it.