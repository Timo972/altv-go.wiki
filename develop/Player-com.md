> Learn how to communicate with one or more players

---

## Sending Data

### Single Player

Send an event to a single client, either using

```go
event.EmitClient(player, "event_name", "arg1", "arg2", "arg3")
```

or

```go
player.Emit("event_name", "arg1", "arg2", "arg3")
```

### Multiple Players

Sending events to multiple players

```go
event.EmitClients([]entity.Player{player1, player2}, "event_name", "arg1", "arg2", "arg3")
```

### Broadcasting

Emitting events to all players connected

```go
event.EmitAllClients("event_name", "arg1", "arg2", "arg3")
```

## Receiving Data

### Single Event Listener

Listening to a specific event

```go
event.On.ClientEvent("event_name", func (p entity.Player, arg1, arg2, arg3 string) {
    fmt.Printf("player %s called event", p.Name())
})
```

### Catch All Events Listener

Listening to all events to catch cheaters for example

```go
event.On.AllClientEvents(func (p entity.Player, eventName, arg1, arg2, arg3 string) {
    if eventName != "trusted" {
        p.Kick("suspicious event call")
    }
})
```
