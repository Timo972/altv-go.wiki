> Understand events and learn how to listen or send them.

---

There are two types of event listeners: ``event.On`` & ``event.Once``.  
Events registered using ``event.Once`` will trigger only once and then automatically unregister themselves.  
When using ``event.On``, the event will be triggered infinitely.  

## alt:V Events

The following example spawns the player after he connected

```go
event.On.PlayerConnect(func (p entity.Player) {
    p.Spawn(alt.Vector3{0,0,72}, 0)
})
```

The code below spawns only the first player that connects

```go
event.Once.PlayerConnect(func (p entity.Player) {
    p.Spawn(alt.Vector3{0,0,72}, 0)
})
```

## Custom Events

The same ``event.On`` & ``event.Once`` logic applies for custom events.

> ⚠️ See what argument types are supported in the [[Serialization Guide|Serialization]]

```go
// Triggers as often as the client calls it
event.On.ClientEvent("event_name", func (p entity.Player) {
    // do something
})
```

```go
// Triggers only 1 time
event.Once.ClientEvent("event_name", func (p entity.Player) {
    // do something
})
```