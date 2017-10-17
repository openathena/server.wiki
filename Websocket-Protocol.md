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

After authenticating, you will start receiving [websocket messages](https://github.com/openathena/server/wiki/Websocket-Messages)
