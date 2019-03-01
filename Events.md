Events are useful when a GUI client wants to receive updates as soon as they arrive to the manager. Events are send over websockets and are preferred over short polling.

The websocket is exposed at `/events` endpoint.

The following events are available:
* `logs` (plural)
* `targetAdded`
* `targetUpdated`

Plural events use the following format:
```json
{
  "topic": "<eventTopic>",
  "payload": []
}
```
where `payload` is an array of objects of the expected event type.

Singular events follow:
```json
{
  "topic": "<eventTopic>",
  "payload": {}
}
```
where `payload` is the event object.