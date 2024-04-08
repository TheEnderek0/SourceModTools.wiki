# ContentBuilder

This tool is used to automatically build a certain (user-defined) filestructure of your sourcemod (but also pretty much everything else that could use this).

## Invoke arugments
### `-pp` or `--progressprint`
- Prints out every file while exporting.
- This will impact performance negatively!

### `--filemanifest <path>`
- Override path to filemanifest.json (with the filename and the extension | this also means you can name it differently.
- Default value for this is `./filemanifest.json` - relative to the current working directory (where you invoke the program from).

### `-l <path>` or `--logfile <path>`
- Specify a path to a logfile.
- Every file (path) will be printed out to that file before the actual export.

### `-s` or `--skipdialog`
- Skips the export path confirmation dialog just before exporting.