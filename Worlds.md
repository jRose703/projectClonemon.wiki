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
Tile[x-size][y-size] --> [Tile](https://github.com/jRose703/projectClonemon/wiki/Worlds#tiles)
## 2D-array of entities
Entity[x-size][y-size] --> Entity
## Boolean status
Worlds can be either enabled or disabled.

# Tiles
![grafik](https://github.com/jRose703/projectClonemon/assets/117487931/a511f3ac-97ba-445f-8d08-7b79ffceff67)
![grafik](https://github.com/jRose703/projectClonemon/assets/117487931/ed2a0176-3168-4594-9d29-f0d6d8ef925a)


# How is the World-Object saved?
The world is saved as a .json file. Using functions located in [ReadAndWrite](https://github.com/jRose703/projectClonemon/wiki/ReadAndWrite)