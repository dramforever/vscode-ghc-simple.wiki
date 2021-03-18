These are not really questions. They are just some things to take note of. Well...

# Open workspace at project root

Please note that projects should be opened so that the top-level configuration file (`stack.yaml`, `cabal.project`, `hie.yaml`, etc.) is at the workspace root. This way the extension can detect the project correctly.

# Restarting GHCi sessions

vscode-ghc-simple tries to watch for changes in crucial configuration files, such as `stack.yaml`, `hie.yaml` or `*.cabal`. It also honors the `dependencies` option in your `hie.yaml`.

If however it does not work and the sessions use stale configuration anyway, or if reasons other than configurations file changing causes stale configuration to be used, you can use the `Restart GHCi sessions` command in the Command Palette to manually restart the GHCi sessions. See [Commands](https://github.com/dramforever/vscode-ghc-simple/wiki/Commands).

Common symptoms that would be solved by this include dependencies not appearing, or extensions specified in `*.cabal` or `package.yaml` not being enabled. If you are affected by this, and the need to restart can be detected from a workspace file change, you can add it to `hie.yaml`, or, if you are using implicit configuration, opening an issue.

# Checking the logs

The full log of interaction between GHCi and this extension can be found by clicking the 'GHC' item on the status bar:

![Status bar item 'GHC'](https://github.com/dramforever/vscode-ghc-simple/raw/master/images/status-bar-ghc.png)

When reporting an issue please also attach relevant log output, ideally (but not necessarily) from a fresh start (`Developer: Reload Window` command) to reproduction of the bug. You can also check there when things go unexpectedly.
