# Install debugger on OS X
```
xcode-select --install
go get -u github.com/derekparker/delve/cmd/dlv
```

If the debugger still doesn't work, try the following:

```
cd $GOPATH/src/github.com/derekparker/delve
make install
```

[Source](https://github.com/derekparker/delve/blob/master/Documentation/installation/osx/install.md)

