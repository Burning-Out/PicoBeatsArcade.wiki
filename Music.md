# Music

## Defining the Tracklist

Music in Pico Beats Arcade is loaded from other carts at runtime. Within the script of the Pico Beats Arcade cart you can define the disks and tracklist by editing the following snippet of code.

ToDo

## Creating a Disk

There are not a lot of restrictions in place when creating a disk of music for Pico Beats Arcade. The main thing to keep in mind is it has to be playable in realtime. Every note in the chosen "game" channel that is not muted will be displayed on the screen as a game element.

You can use any of the four available channels for your game channel. This game channel will be used for the full duration of your track. All other channels will be audible but not rendered as game elements.

### Tips:
* It is possible to create breaks in the gameplay by including empty sheets in your game channel while other channels continue to play music. This can be useful to allow the player a short period where they can recompose themselves ready for the next section.

* When creating very fast songs, it is best to split a single channel across two channels. This allows you to keep one channel as the "playing" channel which will contain all the notes the game will generate, and the second channel can be used to store all the additional notes that you still want to hear but not necessarily play.

* Higher difficulties in Pico Beats Acade introduce additional buttons to the game. These are mapped to certain notes on the scale for each difficulty. Add a full range of notes in your play channel to make the gameplay more exciting. A full list of difficulty mappings can be found here <--Create this link