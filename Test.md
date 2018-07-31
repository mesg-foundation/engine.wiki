# Run all tests with code coverage
```
env MESG_CORE_IMAGE=mesg/core:local go test -cover -v ./...
```

If you use Visual Studio Code you can add the following settings (Preference > Settings)

```
"go.testEnvFile": "${workspaceRoot}/testenv"
```