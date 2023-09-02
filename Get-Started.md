# Setup
Install the usage [[requirements|Requirements]]

# Download and Install the module
1. You can download the module from [releases](https://github.com/Timo972/altv-go/releases/latest).<br />
Depending on your altv-server version, it may be neccessary to [[build the module on your own|Contributing#build-from-source]].
2. Place the ``libgo-module.so`` (linux) and the ``go-module.dll`` (windows) into your alt:V server's ``modules`` folder.
3. Add the go-module to your alt:V server's ``server.toml``
```toml
modules = [
    'go-module'
]
```

Your server directory should look something like this
```sh
# windows
server/
├── cache/
├── data/
├── modules/
    ├── go-module.dll
├── resources/
    ├── chat/
    ├── freeroam/
    ├── voice-chat/
    ├── example/
├── altv-server.exe
├── server.toml
```

# Creating a gamemode
## New go project
Create a new empty project folder and run
```sh
go mod init example-project
```

## Add ``altv-go`` as dependency
To get the latest version of the go api run
```sh
go get -u github.com/timo972/altv-go@latest
```

## Write serverside code
We are going to write a simple resource that spawns a player on connect.
```go
package main

import (
	"github.com/timo972/altv-go/altlog"
	"github.com/timo972/altv-go/entity"
	"github.com/timo972/altv-go/event"
)

func init() {
	event.On.PlayerConnect(onPlayerConnect)
	event.On.Start(onStart)
	event.On.Stop(onStop)
}

func main() {}

func onPlayerConnect(p entity.Player) {
	p.Spawn(0, 0, 0, 0)
}

func onStart() {
	altlog.Println("Hello from ~lb~go")
}

func onStop() {
	altlog.Println("bye")
}
```

## Build your resource
Building the resource is as easy as building a regular golang application.
Simply define an output lib name and set buildmode to c-shared.
```sh
go build -o example-project.dll -buildmode=c-shared
```
The first build will likely run a little slower because the go compiler has to link to a c lib.
All following builds will be at usual go speed.

## Configure `resource.toml`

