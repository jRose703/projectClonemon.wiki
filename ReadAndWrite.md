#Important
Right now, the world.json file is overwritten when the game is saved! If you want to get back to the original save state of world.json and player.json you need to replace these files with the content of the V0 files.

# What is this package used for?
The package is used for saving the world to world.json and the player to player.json, as well as reading the game state from these files at the start of the game ...

# How does all of this work?
The saving and reading is using the library gson from Google --> https://github.com/google/gson

// TODO