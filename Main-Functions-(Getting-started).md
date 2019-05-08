Initialize the entire game

Run this once at the beginning of the game

init(int resX, int resY, int tileSize, str title)

    *int resX = the X of the window resolution

    *int resY = the Y of the window resolution

    *int tileSize = the X and Y length of your Tile objects (Ex. '32' would give you 32x32 pixel Tiles)

    *str title = the displayed title for the window


Close the entire game window

Run this once the game loop has been ended

close()


Calculate all inputs and whether or not the window is open

Run this in the game loop every tick

systemEventHandler()


Checks to see if the window is open

Run this as the condition in the game's main while loop

isOpen()



Example game loop:

import ARPGMaker

init(800, 600, 32, "Example game")

while(ARPGMaker.isOpen()):

    systemEventHandler()

close()


#This code: 

#imports the ARPGMaker module

#initializes the entire game window

#gives you a while loop to run all game logic in

#checks to make sure the window is staying open during the game and will close if X out

#checks for all keyboard and mouse input as well as window information
