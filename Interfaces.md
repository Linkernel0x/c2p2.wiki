## Interfaces

The software works both in **CLI** and **TUI** modes.

### CLI
To use the command line interface, you can run the command using this syntax:

```bash
./c2p2 <module> <action> [--params...] ["input text" | --input-file <path>] [--output-file <path>]
```

### TUI
To use the terminal user interface, you can run the command without arguments:
```bash
./c2p2
```
Once in TUI mode, you'll see on the left side the currently loaded pipeline; on the right side you see an input section that you can edit for quick operations, under this box you'll see a larger one showing outputs and errors. These boxes can be excluded redirecting input or output to external files using the `--input-file` and `--output-file` parameters.
At the bottom of the screen you'll see a command line where you can type commands to modify the pipeline. You can add, remove, and list modules, run the pipeline, import and export it (from and to a .json file), and clear it. You can also type `list` for a quick list of available modules, `help` to see available commands, or type `help` with an argument to see information about a module.

**Commands:**
- `add <id> <module> <action> [--params...]` – Adds a new module to the pipeline
- `remove <id>` – Removes a module from the pipeline
- `list` – Lists all available modules
- `help` – Shows available commands
- `help <module>` – Shows detailed information about a specific module
- `clear` – Resets the current pipeline
- `run` – Executes the current pipeline
- `import <path>` – Imports a pipeline from a .json file
- `export <path>` – Exports the current pipeline to a .json file
- `clear` – Clears the current pipeline