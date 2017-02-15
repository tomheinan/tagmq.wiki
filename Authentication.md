Any client can connect to tagmq via websocket with no credentials, but to actually send and receive messages to and from other clients, the client must first authenticate itself.

The tagmq broker authenticates clients by way of a plugin system. The most straightforward means of authentication involves the `tagmq_webhook_auth` plugin, which will make a request to your server with authentication credentials and expect a structured response in return.

## Clients

### Message format

```json
{"authentication":{...}, "id":"<a guid>"}
```

## Servers

```json
{
  "id":"<a guid>",
  "send": ["asdf", "jkl"],
  "receive": ["foo"]
}
```