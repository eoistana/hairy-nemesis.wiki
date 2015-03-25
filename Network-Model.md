The network structure is divided into multiple parts.  
* Client
* Login
* Client Proxy
* Engine/Server/Map

The first point of contact for the client, will be the login server.  
The client will send a login-request, with username/password. The response will be a token and an address to a proxy server. Unless the client needs to log in again, all further contact will go through the proxy.

During the login-request, the login server will verify the name/password, find an available proxy server, and send a login-notification with the client token.

Next step will be to get a list of characters for the given logged in user, by sending a get-character-list-request to the proxy server. Then a login-character-request is sent to the proxy server with the id of the character.

It's the job of the proxy server to get the list of characters and verify that the character selected can log in, as well as find the correct server/engine/map to contact. The proxy server will then send a login-character-request to the correct server/engine/map.

All actions performed by the user will be sent as commands to the proxy server, which will redirect the command to the correct server/engine/map according to where the character is.

All calls from the client to the proxy server will include the token. The proxy server will verify with the login-server that the token is valid, and the login-server will update the timeout on the token. Tokens that are timed out, will be invalidated and any command using that token will be rejected.

Graceful logout can be done by the client sending a logout-request to the proxy server, which will send a logout-character-request to the server/engine/map, and an expire-token-request to the login-server.

If the login-server automatically expires a token, it will send the logout-request to the proxy server on behalf of the client.