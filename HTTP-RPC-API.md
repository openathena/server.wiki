The HTTP api is the _only_ way to send actions to the server.

Basic auth is required for all requests unless otherwise stated.

- username = team-id
- password = team password (plaintext)


# Requests

Requests are sent to `POST http://<hostname>:43201/rpc`

### CREATE_TEAM

```javascript
//Request Example
{
   "type": "CREATE_TEAM",
   "data": {
      "name": "My Awesome Team",
      "password": "superS3cretP@ssword"
   }
}   


//Response Example
{
   "teamId": "BnLBH3ZfV0sLtDYfxE7Fs9Wm"
}
```
No authentication is required to send this request. Once the "game start" event has been sent, you will receive an error if you try to create a team. This request can only be sent _before_ the game starts.

### MOVE_SUBMARINE

```javascript
//Request Example
{
   "type": "MOVE_SUBMARINE",
   "data": {
      "submarineId": "FXK1ybD0OMleEhcT7sszNHNZ",
      "x": -1,
      "y": 0
   }
}   


//Response Example
// 200 OK
{
   "moveCooldown": 15123
}
```
You must have access to the team that owns this sub to move it. The submarine must move exactly 1 tile in any direction. After successfully moving, it cannot move again until after the `moveCooldown` returned (10 seconds).

### START_GAME

```javascript
{
   "type": "START_GAME"
}
```
No authentication is required to send this request. This transitions the game from the "team selection / creation" state to the actual game.
