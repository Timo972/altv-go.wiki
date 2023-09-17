# Create a project
> Learn how to get started writing alt:V resources in Golang.

---

To develop resources using Golang, make sure to check out the following requirements and recommended tools.

## Requirements

You need to have to following tools installed on your machine:

- [Go >= 1.21.0](https://golang.org/dl/)
- [mingw-w64](#windows-mingw-w64-using-msys2) (for Windows users)
- [GCC >= 9.3.0](https://gcc.gnu.org/install/) (for Linux or macOS users)

## Initialize a new project

After installing Go, create a new empty folder and run ``go mod init`` to initialize a new project.  
In this example we will call our project ``gofreeroom``: 

```sh
# Linux / macOS / Powershell (Windows)
mkdir gofreeroom 
cd gofreeroom 
go mod init gofreeroom
```

### Add ``altv-go`` as dependency

To get the latest version of the go api run
```sh
go get -u github.com/timo972/altv-go@latest
```

### Write serverside code

We are going to write a simple resource that spawns a player on connect.
Create a file called ``main.go`` and paste the following content into it.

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
	p.Spawn(0, 0, 76, 0)
}

func onStart() {
	altlog.Println("Hello from ~lb~go")
}

func onStop() {
	altlog.Println("bye")
}
```

## Build the project

Building the resource is as easy as building a regular golang application.
Simply define an output lib name and set buildmode to c-shared.

```sh
# Linux / macOS
go build -o gofreeroom.so -buildmode=c-shared
# Windows
go build -o gofreeroom.dll -buildmode=c-shared
```

The first build will likely run a little slower because the go compiler has to link to a c lib.
All following builds will be at usual go speed.  

Congratulations 🎉! The ``gofreeroom.so`` (on linux) or ``gofreeroom.dll`` (on windows) library can now be run by the alt:V server.  
[Learn how to properly configure an alt:V resource to run the shared library][Run a resource]

[Documentation]: /index.md
[Quick Start]: /quick-start.md
[Installation]: /get-started/installation.md
[Create a project]: /get-started/create-project.md
[Run a resource]: /get-started/run-resource.md
[Project structure]: /develop/project-structure.md
[Events]: /develop/events.md
[Factories]: /develop/factories.md
[Snippets]: /develop/snippets.md
[Github releases]: https://github.com/timo972/altv-go/releases
[VS Code]: #

<style>
h1,h2,h3,h4 { border-bottom: 0; }
h1 {
    margin-bottom: 0;
}
h2 {
    margin-top: 2.5rem;
    margin-bottom: 0.75rem;
}
</style>