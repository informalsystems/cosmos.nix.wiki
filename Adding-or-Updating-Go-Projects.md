Many of the projects in the cosmos ecosystem use `go`. Cosmos.nix has chosen to use [gomod2nix](https://github.com/tweag/gomod2nix) to manage go dependencies  based off of go.mod and go.sum files. We have created a haskell script for automatically syncing go dependencies, which are locked in a `go-modules.toml` file.

### To add a go project.
- Add the source code as an input to [flake.nix](https://github.com/informalsystems/cosmos.nix/blob/master/flake.nix#L4-L66), usually this is just a github link. The attr name should follow this schema `<project-name>-src`.
- Add an entry to the `packages` attrset within `resources.nix`, for example if you were adding `gaia6` you would add it [here](https://github.com/informalsystems/cosmos.nix/blob/master/resources.nix#L32)
- Add a new directory within `resources/` that matches the name of the attr you added in the previous step, with a `default.nix` file. For [example](https://github.com/informalsystems/cosmos.nix/tree/master/resources/gaia6), the `default.nix` files are usually fairly similar with some minor idiosyncrasies. It should be enough to look at some of the other projects as well as the common issues section below.
- Add an entry to `sync-go-modules/go-source-inputs.nix`. This may seem like a lot, but it allows us to automatically keep the `go-modules.toml` files in sync automatically moving forward. This requires 3 things: 
    - A top level attr name that matches the directory you created within `resources/`
    - An `inputName` field that matches the input name in the flake.nix (`<project-name>-src`)
    - A `storePath` field that interpolates the absolute nix store path, if you don't know what that means just follow this schema `"${<project-name>-src}"`
- Finally, enter the nix shell by running `nix develop` from the root, and then run `syncGoModules`. You can check that everything worked by running `nix flake check`

### To update a go project.
- Run `nix flake lock --update-input <project-name>` or if you want to pin the project to a specific tag / branch you can append that to the input url and enter the nix shell to update the `flake.lock`. An example of an input that uses a tag / branch can be found [here](https://github.com/informalsystems/cosmos.nix/blob/master/flake.nix#L35)
- Enter the nix shell by running `nix develop` from the root, and then run `syncGoModules`. You can check that everything worked by running `nix flake check`.

### Common issues

#### CGO_ENABLED

If you find yourself faced with an error like this:
```
vendor/gopkg.in/olebedev/go-duktape.v3/dbgsockettransport.go:14:16: undefined: Context
vendor/gopkg.in/olebedev/go-duktape.v3/dbgsockettransport.go:16:15: undefined: DebugRequestFunc
vendor/gopkg.in/olebedev/go-duktape.v3/dbgsockettransport.go:17:15: undefined: DebugDetachedFunc
vendor/gopkg.in/olebedev/go-duktape.v3/dbgsockettransport.go:31:30: undefined: Context
vendor/gopkg.in/olebedev/go-duktape.v3/dbgsockettransport.go:33:14: undefined: DebugRequestFunc
vendor/gopkg.in/olebedev/go-duktape.v3/dbgsockettransport.go:34:15: undefined: DebugDetachedFunc
vendor/gopkg.in/olebedev/go-duktape.v3/timers.go:11:10: undefined: Context
vendor/gopkg.in/olebedev/go-duktape.v3/timers.go:30:10: undefined: Context
vendor/gopkg.in/olebedev/go-duktape.v3/timers.go:37:20: undefined: Context
vendor/gopkg.in/olebedev/go-duktape.v3/timers.go:63:22: undefined: Context
vendor/gopkg.in/olebedev/go-duktape.v3/timers.go:63:22: too many errors
```
You might need to add `CGO_ENABLED = "1";` to the `default.nix` for your go project, within the attrset that is an argument to `buildGoApplication`. There is an example [here](https://github.com/informalsystems/cosmos.nix/blob/master/resources/ethermint/default.nix#L10)

#### Tests

If you get an error message from the `check phase` while building, that mentions the `homeless-shelter`, a message like this:
```
    cmd_test.go:27:
                Error Trace:    cmd_test.go:27
                Error:          Received unexpected error:
                                couldn't make client config: mkdir /homeless-shelter: permission denied
                Test:           TestInitCmd
```
You probably need to add this to the attrset that `buildGoApplications` takes as an argument in the `default.nix` for your project. There is an example [here](https://github.com/informalsystems/cosmos.nix/blob/master/resources/ethermint/default.nix#L7-L9).
```nix
  preCheck = ''
    export HOME="$(mktemp -d)"
  '';
```
Nix usually aliases `$HOME` to a directory called `/homeless-shelter` with no permissions enabled, so that your code is forced to avoid impure environment variables. In this case we want to allow a temporary directory for testing purposes.

If the above solution doesn't work, or you get an error message like this:






