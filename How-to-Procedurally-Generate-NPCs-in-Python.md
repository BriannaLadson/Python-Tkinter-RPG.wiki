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
if __name__ == "__main__":
     npc_generator = NPCGenerator()

     # For Testing Only. Remove Later!
     npc_generator.generate_npcs()

     for npc in npc_generator.npcs:
          print(npc.name)

     input()
     ###

     generation_screen()
```

This is the if statement without the test code. It should look like this.

```
if __name__ == "__main__":
     npc_generator = NPCGenerator()

     generation_screen()
```

Now we need to place generation_screen() inside of a while loop.

```
if __name__ == "__main__":
     npc_generator = NPCGenerator()

     while True:
          generation_screen()
```

Next, we need to capture player input and then automatically make it lowercase.

```
if __name__ == "__main__":
     npc_generator = NPCGenerator()

     while True:
          generation_screen()

          choice = input("\n-->").lower()
```

Then we need to check if the user enters the letter g, the letter q, or a digit.

```
if __name__ == "__main__":
     npc_generator = NPCGenerator()

     while True:
          generation_screen()

          choice = input("\n-->").lower()

          if choice == "g":
               pass

          elif choice.isdigit():
               pass

          elif choice == "q":
               pass
```

Entering ‘q’ allows the user to completely exit the program, which we can do by breaking out of the loop.

```
if __name__ == "__main__":
     npc_generator = NPCGenerator()

     while True:
          generation_screen()

          choice = input("\n-->").lower()

          if choice == "g":
               pass

          elif choice.isdigit():
               pass

          elif choice == "q":
               break
```

When the user enters ‘g’, we want to generate a new set of NPCs so we’ll just call the generator’s **generate_npcs** method.

```
if __name__ == "__main__":
     npc_generator = NPCGenerator()

     while True:
          generation_screen()

          choice = input("\n-->").lower()

          if choice == "g":
               npc_generator.generate_npcs()

          elif choice.isdigit():
               pass

          elif choice == "q":
               break
```

Now that we can generate NPCs on command, we need to make it where we can see those NPCs on the Generation Screen. We’ll do that by passing in the list of NPCs and displaying the name of each NPC in a numbered list.

```
def generation_screen(npcs):
     print_title("Generate NPCs")

     print("[G]enerate, [#] View NPC, [Q]uit\n")

     for i, npc in enumerate(npcs, start=1):
          print(f"{i}. {npc.name}")
```

Since we added the NPCs parameter to the generation_screen function, we now have to actually pass the NPCs list from the generator into the function inside of the if statement.

```
if __name__ == "__main__":
     npc_generator = NPCGenerator()

     while True:
          generation_screen(npc_generator.npcs)

          choice = input("\n-->").lower()

          if choice == "g":
               npc_generator.generate_npcs()

          elif choice.isdigit():
               pass

          elif choice == "q":
               break
```

## Result
You should be able to enter ‘g’ to generate a new set of NPCs whose names should appear on the Generation Screen.

<img width="720" height="405" alt="1_9j5nqvpiRnZWH5mYdqbuvA" src="https://github.com/user-attachments/assets/124222a2-b060-41a2-90f0-c38bd653aa1d" />

You should also be able to enter ‘q’ to exit the program. You can tell that it has exited if you can see the current working directory.

<img width="720" height="405" alt="1_yt5-r6I9XC7VCrXSmjZSrw" src="https://github.com/user-attachments/assets/9755b5f8-05eb-4ffd-9e34-f7fdaa6393bb" />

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
 
def generation_screen(npcs):
 print_title("Generate NPCs")
 
 print("[G]enerate, [#] View NPC, [Q]uit\n")
 
 for i, npc in enumerate(npcs, start=1):
  print(f"{i}. {npc.name}")
 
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
 
 while True:
  generation_screen(npc_generator.npcs)
  
  choice = input("\n-->").lower()
  
  if choice == "g":
   npc_generator.generate_npcs()
   
  elif choice.isdigit():
   pass
   
  elif choice == "q":
   break

```

***

# NPC Screen
The final thing we have to add is the NPC Screen that displays all of the NPC’s information. Let’s start by creating a npc_screen function with an npc parameter.

```
def npc_screen(npc):
 pass
```

Now, we’ll add print statements that displays the NPC’s name, race, and profession.

```
def npc_screen(npc):
 print_title(f"NPC: {npc.name}")
 
 print(f"Name: {npc.name}")
 
 print(f"\nRace: {npc.race}")
 
 print(f"\nProfession: {npc.profession}")
```

Then we’ll tell the user that they can hit Enter to exit the NPC Screen and return to the Generation Screen and wait for their input.

```
def npc_screen(npc):
 print_title(f"NPC: {npc.name}")
 
 print(f"Name: {npc.name}")
 
 print(f"\nRace: {npc.race}")
 
 print(f"\nProfession: {npc.profession}")
 
 print("\nPress Enter to go back...")
 
 input()
```

In order to get to the NPC Screen the user has to enter the number that corresponds to the NPC they want to view. The NPCs are displayed with one-based indexing but they’re stored in the generator list with zero-based indexing, meaning that we have to convert the user input from one-based to zero-based.

```
if __name__ == "__main__":
 npc_generator = NPCGenerator()
 
 while True:
  generation_screen(npc_generator.npcs)
  
  choice = input("\n-->").lower()
  
  if choice == "g":
   npc_generator.generate_npcs()
   
  elif choice.isdigit():
   index = int(choice) - 1
   
  elif choice == "q":
   break
```

Now that the input is zero-based, we have to check if there’s an NPC in the list that corresponds to that index. If so, call npc_screen and pass in the correct NPC object.

```
if __name__ == "__main__":
 npc_generator = NPCGenerator()
 
 while True:
  generation_screen(npc_generator.npcs)
  
  choice = input("\n-->").lower()
  
  if choice == "g":
   npc_generator.generate_npcs()
   
  elif choice.isdigit():
   index = int(choice) - 1
   
   if 0 <= index < len(npc_generator.npcs):
    npc_screen(npc_generator.npcs[index])
   
  elif choice == "q":
   break
```

## Result
Now, you should be able to enter a number for an NPC. I entered 1 for example.

<img width="720" height="405" alt="1_2FZdXdKyodBH8gWQnL-Cww" src="https://github.com/user-attachments/assets/bf98a27b-36f6-427b-88a2-a74b3db6a143" />

And then have that NPC’s information displayed on the NPC Screen.

<img width="720" height="405" alt="1_vlLYzLpxZu0e55O1k5PYOQ" src="https://github.com/user-attachments/assets/89ad058a-2b5a-4c4f-bc1c-edaa4c1b28e8" />

## Complete Code
Here’s is the complete code for the project.

```
import os
import random

def print_title(title):
 os.system("cls")
 
 print("-" * len(title))
 
 print(title)
 
 print("-" * len(title))
 
def generation_screen(npcs):
 print_title("Generate NPCs")
 
 print("[G]enerate, [#] View NPC, [Q]uit\n")
 
 for i, npc in enumerate(npcs, start=1):
  print(f"{i}. {npc.name}")
  
def npc_screen(npc):
 print_title(f"NPC: {npc.name}")
 
 print(f"Name: {npc.name}")
 
 print(f"\nRace: {npc.race}")
 
 print(f"\nProfession: {npc.profession}")
 
 print("\nPress Enter to go back...")
 
 input()
 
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
 
 while True:
  generation_screen(npc_generator.npcs)
  
  choice = input("\n-->").lower()
  
  if choice == "g":
   npc_generator.generate_npcs()
   
  elif choice.isdigit():
   index = int(choice) - 1
   
   if 0 <= index < len(npc_generator.npcs):
    npc_screen(npc_generator.npcs[index])
   
  elif choice == "q":
   break
```

***
# Conclusion
You now have a simply system for procedurally generating NPCs using Python. While basic, this shows how games use data and logic to create characters dynamically. From here, you can expand the system with more attributes to make your NPCs more complex.