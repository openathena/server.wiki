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

### SUBMARINE_CREATED
```javascript
{
   x: 0,
   y: 0,
   id: "FXK1ybD0OMleEhcT7sszNHNZ", //unique id for this submarine
   team_id: "7VRxTSqOoQXQ5wNJ8u5Lei2R" //id of the team that owns this submarine
}
```
You will receive this event after the initial `TILE_UPDATED` events, and before the `GAME_STARTED` event to inform your team where your submarines have started. Only the team that owns the submarine will receive this event.

### GAME_STARTED
```javascript
//no data
```
You will receive this once the game starts.