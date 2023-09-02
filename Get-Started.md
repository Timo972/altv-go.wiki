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

# Creating a Gamemode
## New go project
Create a new empty project folder and run
```sh
go mod init [your-project-name]
```

## Add ``altv-go`` as dependency
To get the latest version of the go api run
```sh
go get -u github.com/timo972/altv-go@latest
```
