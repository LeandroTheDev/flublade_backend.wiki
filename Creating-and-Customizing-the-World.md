## Creating A New World
This will teach you how to make the server create and load a new world in database to you edit it

- Create a new js file named with your world name in ``database/worlds/newworld.js``

![image](https://github.com/LeandroTheDev/flublade_backend/assets/106118473/1c301766-f170-40b9-8994-4941534d4115)

- Add this entire code for creating a new table in flublade_worlds on your database
```
//Dependencies
const Sequelize = require('sequelize');
const { worldDatabase } = require('../../start-server');

//Database tables
const world = worldDatabase.define('newworld', {
    id: {
        type: Sequelize.INTEGER,
        autoIncrement: true,
        allowNull: false,
        primaryKey: true
    },
    identification: {
        type: "varchar(500)",
        defaultValue: "I am Visual Only"
    },
    attribute: {
        type: "longtext",
        allowNull: false,
        defaultValue: "{}"
    }
}, {
    //Disable defaults from sequelize
    timestamps: false,
    createdAt: false,
    updatedAt: false,
});

//Create table if not exists
worldDatabase.sync();

//Exports globally
module.exports = worldDatabase;
```
- Configure your world in the world.js file located in ``database/worlds/world.js``
```
//Load my new world
const newworld = require('./newworld');
worlds.push(newworld);
```
- Start the server
## Database Structury
The world can be changed through the database in attributes section, by the recomendation is good to you to make a new column for each attribute you add in the world, add a good identification to easily know what column will do, also if you are crazy you can do everthing in a single column.

### Attributes
All attributes can be reapeated, this means you need to put a number after the attribute ``setTiles0``

- [setTiles](https://github.com/LeandroTheDev/flublade_backend/wiki/_new#settiles)

- [setEntity]()

- [setInteraction]()


## Attributes Structury

### setTiles
Allows you to specific the tiles in the world
> chunkCoordinate: will tell the server what the coordinates to tiles to be appear

> title: Shows a title when the players enter in the chunk, empty strings means no text or not overwrite previous chunk text

> tiles: specifies what the tile will be show, must contain a map 15x15, the number 0 means to not overwrite, that allows the user to overwrite a chunk, the chunk order to be load is in the world.js file in ``database/worlds/world.js``

```
//FULL EXAMPLE
{
  "setTiles0": {
    "chunkCoordinate": "0,0",
    "title": "My World",
    "tiles": [
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
    ]
  },
"setTiles1": {
    "chunkCoordinate": "0,1",
    "title": "My World",
    "tiles": [
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
      [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
    ]
  }
}
```