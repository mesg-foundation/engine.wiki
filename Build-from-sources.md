# Build from source
## Download source
```
mkdir -p $GOPATH/src/github.com/mesg-foundation/core
cd $GOPATH/src/github.com/mesg-foundation/core
git clone https://github.com/mesg-foundation/core.git ./
```
## Install dependencies
```
go get -v -t -u ./...
```
## Start MESG Core
```
./dev-core
```
## Access MESG Core through the CLI
```
./dev-cli
```

