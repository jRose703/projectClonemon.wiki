# What is a world?
![grafik](https://github.com/jRose703/projectClonemon/assets/117487931/e8ab2679-c477-4c67-a34d-8a8e146abc77)

A World is an Object containing 4 variables:
1. Size as an int[] (containing x-size and y-size)
2. 2D-array of tiles
3. 2D-array of entities
4. Boolean status


## Size
The size is a simple array of 2 elements, the x-size and y-size.
## 2D-array of tiles
Tile[x-size][y-size]
--> Tile
## 2D-array of entities
Entity[x-size][y-size]
--> entity
## Boolean status
Worlds can be either enabled or disabled.

# How is the World-Object saved?
The world is saved as a .json file. Using functions located in ReadAndWrite ...
--> ReadAndWrite