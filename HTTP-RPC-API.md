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
   "name": "My Awesome Team",
   "password": "superS3cretP@ssword"
}

//Response Example
{
   "teamId": "BnLBH3ZfV0sLtDYfxE7Fs9Wm"
}
```
No authentication is required to send this request. Once the "game start" event has been sent, you will receive an error if you try to create a team.
