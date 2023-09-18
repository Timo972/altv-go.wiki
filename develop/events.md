> Understand events and learn how to listen or send them.

---

There are two types of event listeners: `event.On` & `event.Once`.  
Events registered using `event.Once` will trigger only once and then automatically unregister themselves.  
When using `event.On`, the event will be triggered infinitely.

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
