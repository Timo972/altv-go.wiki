> Learn how to use entity factories. Use your own entity structs with custom properties.  
> ⛔️ This page may not be up to date.  

---

Entity factories allows you to optimize your server performance by defining the data you need to store in a player or vehicle on compile time.  
This allows much faster data access than via ``.SetData``, ``.Data``.  

## Creating a player factory

1. Create a new player struct

```go
type MyPlayer struct {
    entity.Player
    LoggedIn bool
}
```

2. Create the factory callback

```go
func CreatePlayer(ptr unsafe.Pointer, id uint16) entity.IPlayer {
    p := &MyPlayer{}
    p.SetPointer(ptr)
    p.SetID(id)

    return p
}
```

3. Register the factory

```go
factories.SetPlayerFactory(CreatePlayer)
```

## Usage Example
```go
event.On.PlayerConnect(func (player entity.IPlayer) {
    p := player.(*MyPlayer)
    p.LoggedIn = true
})
```