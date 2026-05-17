# Introduction
<img width="1280" height="720" alt="1_F5M7AhNFxTqPe8jhbe9nsA" src="https://github.com/user-attachments/assets/75e041b3-f9b5-4136-b679-f20a476cb3a4" />

In this guide, you’ll implement a simple JSON modding system in Python. We’ll be coding a character creation system where you can select a race and profession for your character.

With the modding system you’ll be able to add/remove character options without touching the code.

***

# Starter Code
This is the starter code in **main.py** for the project. It imports the **os** module, which we’ll be using later.

```
import os

if __name__ == "__main__":
 pass
```

***

# The Player
First, we need to create a **Player** class, which will store the player character’s race and profession. We’ll set the race and profession to None by default.

```
class Player:
 def __init__(self):
  self.race = None
  
  self.profession = None
```

***

# The Game Object
Next, we’ll create a Game class that will store the Player as well as the available race and profession options. We’ll initialize the Player class and initialize empty lists for the races and professions.

```
class Game:
 def __init__(self):
  self.player = Player()
  
  self.races = []
  
  self.professions = []
```

# The JSON Files
Now, we have to create the JSON files that will determine what races and professions will show up during character creation.

But first, we need to create a folder inside of our project folder that will store those files. Create a folder named **data**.

<img width="1366" height="768" alt="1_DbJ-pmdyv89Cvpfl0DId5g" src="https://github.com/user-attachments/assets/445f5878-9d6a-44a9-8240-beb621dca6a5" />

Inside of **data** we’re going to create a JSON file that defines our first set of character races.

You can name the file whatever you want but it needs to start with **races_** as the prefix. The prefix helps us determine what kind of data this particular JSON file contains. This will be useful later on when we code the logic that actually parses this data into the game.

I want to add Elder Scrolls races into the game so I’ll name my file **races_elderscrolls.json**.

<img width="1366" height="768" alt="1_g40LkC48oq-QuQm-NqKTaA" src="https://github.com/user-attachments/assets/af2e0515-58fe-4697-af95-6885ff2d3d26" />

Now we’re going to add our races into the JSON file as strings inside of a list.

```
[
 "Argonian",
 "Breton",
 "Dark Elf",
 "High Elf",
 "Imperial",
 "Khajiit",
 "Nord",
 "Orc",
 "Redguard",
 "Wood Elf"
]
```

The modding system is going to allow us to parse in multiple JSON files. This means you can have different files that each define their own races.

Let’s add another file. I’ll name mine **races_kenshi.json**.

<img width="1366" height="768" alt="1_moYhRgRGmNc0-IdhVkdC0g" src="https://github.com/user-attachments/assets/a2a6f7ed-3b2d-473d-b8c8-837dd42a4558" />

And add the following races to it.

```
[
 "Hive Prince",
 "Hive Soldier Drone",
 "Hive Worker Drone",
 "Greenlander",
 "Scorchlander",
 "Shek",
 "Skeleton"
]
```

Now let’s do the same thing for professions.

Create another JSON file with the prefix **professions_**. I created **professions_elderscrolls.json**.

<img width="1366" height="768" alt="1_9pYrCW8-Vv0Ahz-t9749mA" src="https://github.com/user-attachments/assets/29a85d31-2996-431e-9269-094555b60798" />

Add a list of professions to the file.

```
[
 "Mage",
 "Thief",
 "Warrior"
]
```

Create another file if you want. I created **professions_kenshi.json**.

<img width="1366" height="768" alt="1_QlUa0HsDXn9WZJVkyD8f_Q" src="https://github.com/user-attachments/assets/d8aca84e-c35d-421b-85af-be7d91f95f74" />

```
[
 "Cook",
 "Engineer",
 "Outlaw"
]
```

***

# JSON Parsing
Next, we need to create the logic that parses the JSON files into the game. We’ll place it in a file called dataparsing.py.

<img width="1366" height="768" alt="1__gIIdeADBNu7HSAHDvKtyQ" src="https://github.com/user-attachments/assets/4f6610b1-8ccc-4c97-81bf-822a128027e8" />

Inside the file, we’ll import the **json** and **os** module.

```
import json
import os
```

Then, we’ll create a function called **load_data** that takes the **Game** object and the data folder path as parameters.

```
def load_data(game, data_path="data"):
 pass
```

Next, we’ll iterate through each file inside of the **data** folder.

```
for file in os.listdir(data_path):
  pass
```

If the current file doesn’t have the .json file extension, we’ll skip to the next file in the folder.

```
for file in os.listdir(data_path):
  if not file.endswith(".json"):
   continue
```

If the current file does have a **.json** extension, we’ll combine the **data** folder path with the file path.

```
path = os.path.join(data_path, file)
```

Now we’ll open the **JSON** file in read mode so we can access its contents.

```
with open(path, "r", encoding="utf-8") as f:
   pass
```

And then load the JSON into Python.

```
with open(path, "r", encoding="utf-8") as f:
   data = json.load(f)
```

Next, we’ll get the JSON file’s prefix.

```
prefix = file.split("_")[0] + "_"
```

Based on the prefix, we’re going to call a specific function to parse the data. If the prefix is races_ we’ll call the function **load_races**. If the prefix is **professions_**, we’ll call **load_professions**.

First, we need to create those functions. **load_races** is going to take in the game object and the loaded JSON data as parameters.

```
def load_races(game, data):
 pass
```

Next, we’ll store the races that are inside of the JSON data in the Game object’s races list. We’ll combine the existing races list with the newly loaded data.

```
def load_races(game, data):
 game.races = game.races + data
```
Then we’ll convert it into a dictionary to prevent duplicates.

```
def load_races(game, data):
 game.races = dict.fromkeys(game.races + data)
```

Finally, we’ll convert the dictionary back into a list.

```
def load_races(game, data):
 game.races = list(dict.fromkeys(game.races + data))
```

We’ll do the same thing for **load_professions**.

```
def load_professions(game, data):
 game.professions = list(dict.fromkeys(game.professions + data))
```

Now, we’ll store those two functions inside of a global dictionary called PREFIX_LOADERS, using the file prefixes as the keys.

```
PREFIX_LOADERS = {
 "races_": load_races,
 "professions_": load_professions,
}
```

Back inside of load_data, we can now get the proper loader function by using the prefix.

```
loader_func = PREFIX_LOADERS.get(prefix)
```

Finally, if the loader function exists, we want to call it and pass in the **Game** object and the **JSON** data.

```
if loader_func:
   loader_func(game, data)
```

Now that the parser is done, we’ll want to quickly test it before continuing. First import **dataparsing.py** into the **main.py** file.

```
import dataparsing
```

Inside of the if statement, initialize the Game object.

```
if __name__ == "__main__":
 game = Game()
```

Call the **load_data** function inside of **dataparsing.py** and pass in the game instance.

```
dataparsing.load_data(game)
```

Finally, we’ll print the game.races and game.professions to ensure that everything is being parsed correctly.

```
print(game.races)
print(" ")
print(game.professions)
```

## Result
If you run the code, you should see both your game’s races and professions printed to the console.

<img width="1366" height="768" alt="1_FaT6j59QWs_iqXfkdhxCYA" src="https://github.com/user-attachments/assets/2f4e148b-8081-4499-92cc-97bf2047c1dc" />

## Section Code
Here’s the code for **main.py**.

```
import os
import dataparsing

class Player:
 def __init__(self):
  self.race = None
  
  self.profession = None
  
class Game:
 def __init__(self):
  self.player = Player()
  
  self.races = []
  
  self.professions = []

if __name__ == "__main__":
 game = Game()
 
 dataparsing.load_data(game)
 
 print(game.races)
 print(" ")
 print(game.professions)
```

Here’s the code for **dataparsing.py**.

```
import json
import os

def load_data(game, data_path="data"):
 for file in os.listdir(data_path):
  if not file.endswith(".json"):
   continue
   
  path = os.path.join(data_path, file)
  
  with open(path, "r", encoding="utf-8") as f:
   data = json.load(f)
   
  prefix = file.split("_")[0] + "_"
  
  loader_func = PREFIX_LOADERS.get(prefix)
  
  if loader_func:
   loader_func(game, data)
  
def load_races(game, data):
 game.races = list(dict.fromkeys(game.races + data))
 
def load_professions(game, data):
 game.professions = list(dict.fromkeys(game.professions + data))
 
PREFIX_LOADERS = {
 "races_": load_races,
 "professions_": load_professions
```

Here are the race **JSON** files inside of the **data** folder.

**races_elderscrolls.json**

```
[
 "Argonian",
 "Breton",
 "Dark Elf",
 "High Elf",
 "Imperial",
 "Khajiit",
 "Nord",
 "Orc",
 "Redguard",
 "Wood Elf"
]
```

**races_kenshi.json**

```
[
 "Hive Prince",
 "Hive Soldier Drone",
 "Hive Worker Drone",
 "Greenlander",
 "Scorchlander",
 "Shek",
 "Skeleton"
]
```

**professions_elderscrolls.json**

```
[
 "Mage",
 "Thief",
 "Warrior"
]
```

**professions_kenshi.json**

```
[
 "Cook",
 "Engineer",
 "Outlaw"
]
```

***

# Character Creation
Now that the JSON parser is working, the next step is to implement the parsed data into a character creation system.

## Character Race
First, we need to remove the test code in main.py from the previous section.

This is before removing the test code.

```
if __name__ == "__main__":
 game = Game()
 
 dataparsing.load_data(game)
 
 print(game.races)
 print(" ")
 print(game.professions)
```

This is after removing the test code.

```
if __name__ == "__main__":
 game = Game()
 
 dataparsing.load_data(game)
```

The character creation system is going to have multiple screens. We’ll start by creating a function that will print out a formatted title for each screen.

We’ll call it **print_title** and give it a title parameter.

```
def print_title(title):
 pass
```

Next, we’ll clear the console.

```
def print_title(title):
 os.system('cls')
```

The displayed title is going to be printed in-between two lines of dashes to give it a formatted look. The number of dashes is equal to the number of characters in the title string.

```
def print_title(title):
 os.system('cls')
 
 print('-' * len(title))
 
 print('-' * len(title))
```

Now, we just have to print the title in-between the two lines of dashes.

```
def print_title(title):
 os.system('cls')
 
 print('-' * len(title))
 
 print(title)
 
 print('-' * len(title))
```

The first screen in the character creation system is the race screen, so we’ll add a method called **choose_race** to the **Game** object.

```
def choose_race(self):
  pass
```

Next, we’ll store **self.player** into a **player** variable.

```
def choose_race(self):
  player = self.player
```

While the player doesn’t have a valid race, we want to continue displaying the choose race screen.

```
def choose_race(self):
  player = self.player
  
  while player.race == None:
```

Then we’ll display the screen title.

```
def choose_race(self):
  player = self.player
  
  while player.race == None:
   print_title("Character Creation - Race")
```

Now we’ll display each of the race options.

```
def choose_race(self):
  player = self.player
  
  while player.race == None:
   print_title("Character Creation - Race")
   
   for i, race in enumerate(self.races, start=1):
    print(f"{i}. {race}")
```

Next, we’ll get the player’s choice by using a try/except block.

```
def choose_race(self):
  player = self.player
  
  while player.race == None:
   print_title("Character Creation - Race")
   
   for i, race in enumerate(self.races, start=1):
    print(f"{i}. {race}")
    
   try:
    pass
    
   except ValueError:
    pass
```

First, we’ll get the player’s input.

```
def choose_race(self):
  player = self.player
  
  while player.race == None:
   print_title("Character Creation - Race")
   
   for i, race in enumerate(self.races, start=1):
    print(f"{i}. {race}")
    
   try:
    choice = int(input("\n-->"))
    
   except ValueError:
    pass
```

Second, we’ll make sure that the choice maps to one of the races and then assign the race to the player character. If the choice doesn’t map to a race, we’ll raise a **ValueError**.

```
def choose_race(self):
  player = self.player
  
  while player.race == None:
   print_title("Character Creation - Race")
   
   for i, race in enumerate(self.races, start=1):
    print(f"{i}. {race}")
    
   try:
    choice = int(input("\n-->"))
    
    if 1 <= choice <= len(self.races):
     player.race = self.races[choice - 1]
     
    else:
     raise ValueError
    
   except ValueError:
    pass
```

Then we’ll add a **create_character** method to the **Game** object and call the **choose_race** method inside of it.

```
def create_character(self):
  self.choose_race()
```

Finally, we’ll call **game.create_character** inside of the if statement at the bottom of **main.py**.

```
if __name__ == "__main__":
 game = Game()
 
 dataparsing.load_data(game)
 
 game.create_character()
```

## Result
If you run the code, you should see a list of all of the race options you modded in and should be able to select one with no errors.

<img width="1400" height="788" alt="1_bYcpuvWYSe0sw1sgM1XlGA" src="https://github.com/user-attachments/assets/32d38660-b8b3-472a-96e1-728981bcce83" />

## Character Profession
The next screen we’re going to work on is the character profession screen. Let’s add a **choose_profession** method to the **Game** object.

```
def choose_profession(self):
  pass
```

Like before, we’ll store **self.player** inside of a player variable, continue displaying the screen as long as **player.profession** is **None**, and display the title screen.

```
def choose_profession(self):
  player = self.player
  
  while player.profession == None:
   print_title("Character Creation - Profession")
```

Then we’re going to display the professions as a numbered list.

```
def choose_profession(self):
  player = self.player
  
  while player.profession == None:
   print_title("Character Creation - Profession")
   
   for i, profession in enumerate(self.professions, start=1):
    print(f"{i}. {profession}")
```

Next, we’ll get player input and assign the chosen profession to the player character.

```
def choose_profession(self):
  player = self.player
  
  while player.profession == None:
   print_title("Character Creation - Profession")
   
   for i, profession in enumerate(self.professions, start=1):
    print(f"{i}. {profession}")
    
   try:
    choice = int(input("\n-->"))
    
    if 1 <= choice <= len(self.professions):
     player.profession = self.professions[choice - 1]
     
    else:
     raise ValueError
   
   except ValueError:
    pass
```

Finally, we’ll call **choose_profession** inside of the **create_character** method.

```
def create_character(self):
  self.choose_race()
  
  self.choose_profession()
```

## Result
<img width="1400" height="788" alt="1_d-_bw-66fJnA6azB7_oiKA" src="https://github.com/user-attachments/assets/3161b6fe-59ed-437f-ab6e-7c0ba6b21572" />

If you run the code, you should see a list of all of the profession options you modded in and should be able to select one with no errors.

## Character Sheet
The last thing to do is to display a character sheet so that the player can see what kind of character they created. We’ll need to add a **character_sheet** method to the **Game** object.

```
def character_sheet(self):
  pass
```

Now, we’ll store **self.player** in a player variable and display the screen name.

```
def character_sheet(self):
  player = self.player
  
  print_title("Character Sheet")
```

Then we’ll print the character’s race and profession.

```
def character_sheet(self):
  player = self.player
  
  print_title("Character Sheet")
  
  print(f"Race: {player.race}")
  
  print(f"Profession: {player.profession}")
```

Finally, we’ll call **character_sheet** inside of the **create_character** method.

```
def create_character(self):
  self.choose_race()
  
  self.choose_profession()
  
  self.character_sheet()
```

## Result
You should now be able to complete the entire character creation process. Starting with choosing your character’s race.

<img width="1400" height="788" alt="1_F5M7AhNFxTqPe8jhbe9nsA" src="https://github.com/user-attachments/assets/170e32d2-b8b8-4096-a984-76fcc5200269" />

Choosing your character’s profession.

<img width="1400" height="788" alt="1_beGopVaoYayeW-YiwQxKow" src="https://github.com/user-attachments/assets/1ae18285-3ef6-461e-b84b-3bbfebad446e" />

And finally viewing your character’s information in the character sheet.

<img width="1400" height="788" alt="1_ApsJoTkBVwf0vP-0JGzFgQ" src="https://github.com/user-attachments/assets/627fe490-12f1-433c-9c4a-ac27dd7033ff" />

## Complete Code
Here’s the code for the entire project.

**main.py**

```
import os
import dataparsing

def print_title(title):
 os.system('cls')
 
 print('-' * len(title))
 
 print(title)
 
 print('-' * len(title))

class Player:
 def __init__(self):
  self.race = None
  
  self.profession = None
  
class Game:
 def __init__(self):
  self.player = Player()
  
  self.races = []
  
  self.professions = []
  
 def create_character(self):
  self.choose_race()
  
  self.choose_profession()
  
  self.character_sheet()
  
 def choose_race(self):
  player = self.player
  
  while player.race == None:
   print_title("Character Creation - Race")
   
   for i, race in enumerate(self.races, start=1):
    print(f"{i}. {race}")
    
   try:
    choice = int(input("\n-->"))
    
    if 1 <= choice <= len(self.races):
     player.race = self.races[choice - 1]
     
    else:
     raise ValueError
    
   except ValueError:
    pass
    
 def choose_profession(self):
  player = self.player
  
  while player.profession == None:
   print_title("Character Creation - Profession")
   
   for i, profession in enumerate(self.professions, start=1):
    print(f"{i}. {profession}")
    
   try:
    choice = int(input("\n-->"))
    
    if 1 <= choice <= len(self.professions):
     player.profession = self.professions[choice - 1]
     
    else:
     raise ValueError
   
   except ValueError:
    pass
    
 def character_sheet(self):
  player = self.player
  
  print_title("Character Sheet")
  
  print(f"Race: {player.race}")
  
  print(f"Profession: {player.profession}")

if __name__ == "__main__":
 game = Game()
 
 dataparsing.load_data(game)
 
 game.create_character()
```

**dataparsing.py**

```
import json
import os

def load_data(game, data_path="data"):
 for file in os.listdir(data_path):
  if not file.endswith(".json"):
   continue
   
  path = os.path.join(data_path, file)
  
  with open(path, "r", encoding="utf-8") as f:
   data = json.load(f)
   
  prefix = file.split("_")[0] + "_"
  
  loader_func = PREFIX_LOADERS.get(prefix)
  
  if loader_func:
   loader_func(game, data)
  
def load_races(game, data):
 game.races = list(dict.fromkeys(game.races + data))
 
def load_professions(game, data):
 game.professions = list(dict.fromkeys(game.professions + data))
 
PREFIX_LOADERS = {
 "races_": load_races,
 "professions_": load_professions,
}
```

***

# Conclusion
You now have a simple JSON modding system that allows you to add new races and professions to your game without modifying the code itself. This same approach can later be expanded to support other types of game data like items, enemies, spells, and quests.