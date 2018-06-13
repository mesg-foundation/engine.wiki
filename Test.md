# Run all tests with code coverage
```
env CORE.IMAGE=mesg/core:local go test -cover -v ./...
```

If you use Visual Studio Code you can add the following settings (Preference > Settings)

```
"go.testEnvFile": "${workspaceRoot}/testenv"
```