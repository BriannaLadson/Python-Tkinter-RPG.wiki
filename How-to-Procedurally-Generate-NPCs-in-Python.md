<img width="1100" height="619" alt="1_djIw0mUaNuW94E-sT-IvnQ" src="https://github.com/user-attachments/assets/100af6ad-41b1-482c-945e-5c4070ca196d" />

# Introduction
In this guide, you’ll procedurally generate NPCs by randomly generating their:

* First & Last Name
* Race
* Profession

While not visually impressive, this project will help illustrate what’s happening in the background of games that have some sort of NPC generation.

***

# Starter Code
This is the starter code for the project. It imports the os and random modules, which we’ll be using later.

```
import os
import random

if __name__ == "__main__":
     pass
```

***

# Generation Screen
The generation screen is where you'll be able to generate a new set of NPCs, select an NPC to view more details, and exit the program.

## Screen Title
<img width="720" height="405" alt="1_vkkas1YF9-mUlI3eICyFhg" src="https://github.com/user-attachments/assets/fc5e40a2-5457-48a5-9c91-c0c1da8e8826" />

For now we’ll just focus on getting something up on the console.

First we’ll write a function that’ll print out a formatted title for the screen. We’ll call it **print_title** and give it a title parameter.

```
def print_title(title):
     pass
```

We’ll start the function off by clearing the console.

```
def print_title(title):
     os.system("cls")
```

The displayed title is going to printed in-between to lines of dashes to give it a formatted look. The number of dashes is equal to the number of characters in the title string.

```
def print_title(title):
     os.system("cls")

     print("-"  * len(title))
     print("-" * len(title))
```

Now, we just have to print the title in-between the two lines of dashes.

```
def print_title(title):
     os.system("cls")

     print("-" * len(title))

     print(title)

     print("-" * len(title))
```

Then, we’re going to create a function called **generation_screen** and call **print_title**.

```
def generation_screen():
     print_title("Generate NPCs")
```

Next, we’ll call **generation_screen** inside of the if statement.

```
if __name__ == "__main__":
     generation_screen()
```

## Controls
We also need to display to the user what buttons they can press to control the program. That’s a simple print statement inside of **generation_screen**.

```
def generation_screen():
     print_title("Generate NPCs")

     print("[G]enerate, [#] View NPC, [Q]uit\n")
```

## Result
If you run the code, you should get something like this.

<img width="720" height="405" alt="1_Qf75eaP3n5hyNwrDIYOdjQ" src="https://github.com/user-attachments/assets/6d77867b-6379-476e-a0d6-8307a7938913" />

## Section Code
Here is the code for this section.

```
import os
import random

def print_title(title):
     os.system("cls")

     print("-" * len(title))

     print(title)

     print("-" * len(title))

def generation_screen():
     print_title("Generate NPCs")

     print("[G]enerate, [#] View NPC, [Q]uit\n")

if __name__ == "__main__":
     generation_screen()
```

# NPC Generator
The NPC Generator is meant to hold all of the possible data and logic that is used to generate an NPC.

Let's start off with just creating the class.

```
class NPCGenerator:
     def __init__(self):
          pass
```

Now we need a list that’s going to store all of the NPCs that will be generated later on.

```
class NPCGenerator:
     def __init__(self):
          self.npcs = []
```

NPCs are going to be given a random first and last name so we need to store a list of first names and a list of last names.

Starting with first names.

```
class NPCGenerator:
     def __init__(self):
          self.npcs = []

          self.first_names = [
               "Aelric",
               "Lyanna",
               "Thorne",
               "Elowen",
               "Kael",
          ]
```

And then last names.

```
class NPCGenerator:
     def __init__(self):
          self.npcs = []

          self.first_names = [
               "Aelric",
               "Lyanna",
               "Thorne",
               "Elowen",
               "Kael",
          ]

          self.last_names = [
               "Stormveil",
               "Nightwhisper",
               "Ironwood",
               "Duskryn",
               "Shadowmere",
          ]
```

NPCs will also be assigned a random race so we need to create a list for that.

```
class NPCGenerator:
     def __init__(self):
          self.npcs = []

          self.first_names = [
               "Aelric",
               "Lyanna",
               "Thorne",
               "Elowen",
               "Kael",
          ]

          self.last_names = [
               "Stormveil",
               "Nightwhisper",
               "Ironwood",
               "Duskryn",
               "Shadowmere",
          ]

          self.races = [
               "Human",
               "Dwarf",
               "Elf",
               "Goblin",
               "Ork",
          ]
```

Finally, NPCs will be randomly assigned a profession so we’ll also need a list for that.

```
class NPCGenerator:
     def __init__(self):
          self.npcs = []

          self.first_names = [
               "Aelric",
               "Lyanna",
               "Thorne",
               "Elowen",
               "Kael",
          ]

          self.last_names = [
               "Stormveil",
               "Nightwhisper",
               "Ironwood",
               "Duskryn",
               "Shadowmere",
          ]

          self.races = [
               "Human",
               "Dwarf",
               "Elf",
               "Goblin",
               "Ork",
          ]

          self.professions = [
               "Warrior",
               "Mage",
               "Thief",
          ]
```

We currently have all of the necessary NPC data, now we need to create the logic that actually generates the NPC.

We’ll start off with creating a method called generate_npcs. The function will clear out the current list of NPCs and then generate a set number of new NPCs.

```
def generate_npcs(self):
     self.npcs = []
  
     for _ in range(10):
          self.generate_npc()
```

Now we have to create the method called generate_npc.

```
def generate_npc(self):
     pass
```

This function is focused on randomly selecting the data for each NPC so we’ll start by randomly selecting a first and last name.

```
def generate_npc(self):
     first_name = random.choice(self.first_names)
     last_name = random.choice(self.last_names)
```

Then we’ll randomly select a race.

```
def generate_npc(self):
     first_name = random.choice(self.first_names)
     last_name = random.choice(self.last_names)

     race = random.choice(self.races)
```

Finally, we’ll randomly select a profession.

```
def generate_npc(self):
     first_name = random.choice(self.first_names)
     last_name = random.choice(self.last_names)

     race = random.choice(self.races)

     profession = random.choice(self.professions)
```

The names, race, and profession are now going to be passed into an NPC class object, which we’ll create a little later.

```
def generate_npc(self):
     first_name = random.choice(self.first_names)
     last_name = random.choice(self.last_names)

     race = random.choice(self.races)

     profession = random.choice(self.professions)

     npc = NPC(
          first_name,
          last_name,
          race,
          profession
     )
```

Now we’ll just store the npc inside of the npcs list.

```
def generate_npc(self):
     first_name = random.choice(self.first_names)
     last_name = random.choice(self.last_names)

     race = random.choice(self.races)

     profession = random.choice(self.professions)

     npc = NPC(
          first_name,
          last_name,
          race,
          profession
     )

     self.npcs.append(npc)
```

Next, we have to create the NPC class that’s going to hold the randomized data and store them as attributes.

```
class NPC:
     def __init__(self, first_name, last_name, race, profession):
          self.first_name = first_name

          self.last_name = last_name

          self.name = f"{first_name} {last_name}"

          self.race = race

          self.profession = profession
```

At the top of the if statement, we have to initialize the NPC Generator.

```
if __name__ == "__main__":
     npc_generator = NPCGenerator()
```

Just to make sure that its working, we’ll call the generator’s generate_npcs method, print each of the generated NPCs names, and then wait for player input to prevent the names from being cleared from the console.

```
if __name__ == "__main__":
     npc_generator = NPCGenerator()

     # For Testing Only. Remove Later!
     npc_generator.generate_npcs()

     for npc in npc_generator.npcs:
          print(npc.name)

     input()
```

## Result
You should see a list of names printed out when you run the code.

<img width="720" height="405" alt="1_vr0vUjEPxthwui_THWxlMg" src="https://github.com/user-attachments/assets/294a1864-7fef-40c2-8b9d-3314759e9d9d" />

If you hit any key, the Generation Screen should appear afterwards.

<img width="720" height="405" alt="1_Qf75eaP3n5hyNwrDIYOdjQ" src="https://github.com/user-attachments/assets/de44c241-ad8a-483c-87c5-0e0ac28eb66c" />

## Section Code
Here is the code for this section.

```
import os
import random

def print_title(title):
     os.system("cls")
 
     print("-" * len(title))
 
     print(title)
 
     print("-" * len(title))
 
def generation_screen():
     print_title("Generate NPCs")
 
     print("[G]enerate, [#] View NPC, [Q]uit\n")
 
class NPCGenerator:
     def __init__(self):
          self.npcs = []
  
          self.first_names = [
               "Aelric",
               "Lyanna",
               "Thorne",
               "Elowen",
               "Kael",
          ]
  
          self.last_names = [
               "Stormveil",
               "Nightwhisper",
               "Ironwood",
               "Duskryn",
               "Shadowmere",
          ]

          self.races = [
               "Human",
               "Dwarf",
               "Elf",
               "Goblin",
               "Ork",
          ]

          self.professions = [
               "Warrior",
               "Mage",
               "Thief",
          ]
  
     def generate_npcs(self):
          self.npcs = []

          for _ in range(10):
               self.generate_npc()

     def generate_npc(self):
          first_name = random.choice(self.first_names)
          last_name = random.choice(self.last_names)
  
          race = random.choice(self.races)
  
          profession = random.choice(self.professions)
  
          npc = NPC(
               first_name,
               last_name,
               race,
               profession
          )
  
          self.npcs.append(npc)
  
class NPC:
      def __init__(self, first_name, last_name, race, profession):
            self.first_name = first_name
  
            self.last_name = last_name
  
            self.name = f"{first_name} {last_name}"
  
            self.race = race
  
            self.profession = profession

if __name__ == "__main__":
     npc_generator = NPCGenerator()
 
     #For Testing Only. Remove Later!
     npc_generator.generate_npcs()
 
     for npc in npc_generator.npcs:
          print(npc.name)
  
     input()
     ###
 
     generation_screen()
```

***

# Adding User Input
Now, we need to connect the NPC Generator to the Generation Screen by adding player input but first we need to remove the test code from the previous section.

This is the if statement with the test code.

```

```