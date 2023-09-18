> Learn how serialization works

---

## Supported Types

Supported arguments types for **MetaData**, **Script events** and  are: 
- `[]byte` 
- `map` 
- `bool`
. `int` (8-64)
- `uint` (16-64)
- `float` (32,64)
- `string`
- `Player`
- `Vehicle`
- `Vector3`
- `Vector2`
- `Blip`
- `VoiceChannel`
- `ColShape`
- `Checkpoint`
- any type listed here as array e.g. int[].  

Its recommended to serialize arrays and dicts before sending them to the player  
due to **degraded MValue encode/decode performance** caused by cgo.  
Byte arrays are excluded.

<!--Also any dictionary in dictionary, array in array, ect. endless depth types are supported, because they are resolved recursively.-->

## Conversion Table

| Go type                             | alt:V Type          |
| ----------------------------------- | ------------------- |
| int, int8, int16, int32, int64      | MValueInt           |
| uint, uint8, uint16, uint32, uint64 | MValueInt? not sure |
| bool                                | MValueBool          |
