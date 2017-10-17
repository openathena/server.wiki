# Events
You will receive events for any state changes in the game that are visible to you.

### TEAM_CREATED
```javascript
{
   id: "nnK2FQ7Vq91LmGzRNnmA6ecu",
   name: "My Awesome Team"
}
```
A team was created. You can act on behalf of this team if you know the password that was used to create it.

### TILE_UPDATED
```javascript
{
   x: 0,
   y: 0,
   tile: {
      type: "WATER"
   }
}
```
You will receive a `TILE_UPDATED` event each time any attribute of a tile changes, along with the x/y [coordinate](https://github.com/openathena/server/wiki/Coordinate-System) of the tile that changed.
You will receive _at least_ one `TILE_UPDATED` event for every tile in the game before receiving a `GAME_STARTED` event. It is possible to receive more `TILE_UPDATED` events later.

### GAME_STARTED
```javascript
//no data
```
You will receive this once the game starts.