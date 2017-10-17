A websocket connection is used to send real-time events to the client, and is the _only_ way to receive events from the server.
```javascript
var ws = new WebSocket("ws://<SERVER_ADDRESS>:43202");
```

To receive messages
```javascript
ws.onmessage = function(wsMessage){
   let message = wsMessage.data;
   // process message here
};
```

To send requests
```javascript
let request = //...
ws.send(JSON.stringify(request))
```

# Requests

After establishing a connection, you must choose which mode to listen in before any events will be received.
Do this by sending a JSON request on the websocket.

You should first connect as an Observer, which lets you see public messages such as when teams are created.
```javascript
{
   type: "OBSERVE"
}
```

Once you have created your own team (see the RPC API), or received credentials to another team, you may authenticate, which lets you see messages only visible to your team, as well as public messages
```javascript
{
   type: "AUTH",
   data: {
      username: "<TEAM_ID>", //id can be retrieved by using the "OBSERVE" mode and looking at team creation events
      password: "<TEAM_PASSWORD>" //you must get this from whoever created the team
   }
}
```

The above 2 requests are the _only_ requests supported on a websocket.
You may change authentication at any time.


# Messages
These are all the messages you can receive.

### EVENT
```javascript
{
   type: "EVENT",
   data: {
      type: "<EVENT_TYPE>",
      data: {/* ... */} //This data field is optional and may not exist for some events (such as `GAME_STARTED`)
   }  
}
```
Events are generated from state changes in the game. All possible events are described later.

### HISTORY
```javascript
{
   type: "HISTORY",
   data: [
      {/* ... */}
   ]
}
```
`HISTORY` messages contain a list of messages that were generated before you started listening for events.
You may receive multiple `HISTORY` messages immediately after you start listening on a websocket.
The last `HISTORY` message received will contain an empty `data` array, this means you have received all past events and will no longer receive any new `HISTORY` messages. You are now receiving real-time messages.
These messages are useful if you lose connection, or connect to the game after it starts. The events can be played back in the client to load all state about a current game.

### RESET
```javascript
{
   type: "RESET"
}
```
When a `RESET` message is received, clients should reset all game state. This currently happens when authentication is changed on a websocket, but more uses may be added in the future.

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
