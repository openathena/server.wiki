# Messages
These are all the messages you can receive.

### EVENT
```javascript
{
   type: "EVENT",
   data: {
      type: "<EVENT_TYPE>",
      serverTime: 1234,
      data: {/* ... */} //This data field is optional and may not exist for some events (such as `GAME_STARTED`)
   }  
}
```
Events are generated from state changes in the game. All possible events are described [here](https://github.com/openathena/server/wiki/Websocket-Events).
See [server time](https://github.com/openathena/server/wiki/Server-Time) for more information on the timestamp included here.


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
When a `RESET` message is received, clients should reset all game state (except any saved credentials). This currently happens when authentication is changed on a websocket, but more uses may be added in the future.
