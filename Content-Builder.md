# ContentBuilder

This tool is used to automatically build a certain (user-defined) filestructure of your sourcemod (but also pretty much everything else that could use this).

## Usage: Content Builder [-h] [-v] [-y] [-nl] [-dr | -nt] [-wd WD] [-t THREADS] config

   
### positional arguments:  
- config - Path to the config file used to specify the tree structure. 

### options:  
- `-h`, `--help` - Show this help message and exit  
- `-v`, `--verbose` - Specify if the program should print out more information.  
- `-y`, `--yes` - Skip the confirmation dialog and immediately proceed to copy the files.  
- `-nl`, `--nolog` - Don't create log files.  
- `-dr`, `--dryrun` - Perform a dry run - don't actually copy the files, only print out the filestructure.  
- `-nt`, `--notree` - Skip performing the file tree calculations. Saves memory and time if you are certain the config is correct, as this won't show you the filestructure before exporting. `--yes` automatically sets this to true.  
- `-wd WD`, `--working_dir WD` - Override the working directory of the program (or set it, if it's not in the config).  
- `-t THREADS`, `--threads THREADS` - Maximum amount of threads this program can use. Default value is half of available threads.  


## Config file (.vdf)
This is a configuration file for the script. It defines what to export, what to not export, how to export, etc.
The structure is as follows

`filemanifest.json`
```kv
"Config name" { // Set by the user, can be custom
    <base_options> // Base configuration options, see the "


}
```
### `workingdir`
- This specifies the working directory of the program. 
- **All of the paths defined in filemanifest will be relative to this location**
- This is not a full path, rather the program searches every `Path.parents[i]` and check if the `stem` is equal to that name.
  - Basically speaking it will automatically detect the actual path for the name specified (this ensures compability across different systems)
  - For example in this case, it could be `C:\Program Files\Steam\steamapps\common\MyMod`

### `exportdir`
- Directory where the program will export to.
- Relative to workingdir of course.
- Unless skip dialog is specified, a confirmation dialog will appear just before exporting, printing out the full path of export (for safety :] )

### `export`
- This is a list of `<export_block>`s (explained below).
- These blocks have an order! Meaning that they will get exported one by one, not all merged together.
  - The order is from top to bottom.
  - You can use that order for example to override specific files, for example gameinfo.txt which may be need to be different in the released build.

## <export_block>
This is the actual block that contains most of the export information. Some paramaters are optional, but to some degree (explained below).
```json
{
            "path_relative": "game/",
            "path": "game/mymod",
            "export_all": true,

            "blacklist": {
                "files": [
                    "blacklistedfile.extension",
                    "README.md"
                ],
                "folders": [
                    "somefolder"
                ],
                "filetypes": [
                    ".vmx"
                ]
            },
            "whitelist": {
                "files": [
                    "README.md"
                ]
            }
}
```

For the sake of explanation let's assume our mod filestructure is:
```
MyMod
├───deploy
│   ├───Build
│   └───buildscript
└───game
    ├───mymod
    └───other_stuff
        └───portal2_assets
```

### Path
- This specifies the directory which will be exported.
- The path itself is relative to workingdir.

### Path_relative
- This specifies how to relate the `exportdir` to `path`.
- This path itself is relative to workingdir.
  - Given the example above, after the export the `mymod` folder will be copied over to `Build`, like so:
```
MyMod
├───deploy
│   ├───Build
|   |   └───mymod         <===== HERE
│   └───buildscript
└───game                 <== Relative to
    ├───mymod
    └───other_stuff
        └───portal2_assets
```
  - If the `path` would be `game/other_stuff`, then
```
MyMod
├───deploy
│   ├───Build
|   |   └───other_stuff          <=== HERE
|   |       └───portal2_assets
│   └───buildscript
└───game                       <== Relative to
    ├───mymod
    └───other_stuff
        └───portal2_assets
```
  - If `path` is `game/other_stuff` and `path_relative` is `game/other_stuff`
```
MyMod
├───deploy
│   ├───Build
|   |   └───portal2_assets    <=== HERE
│   └───buildscript
└───game                       
    ├───mymod
    └───other_stuff            <== Relative to
        └───portal2_assets
```

### export_all
- Makes the program detect ALL of the files in `path` (recursively).
- Optional (defaults to **True**)

### whitelist
- Specifies files that need to be exported.
- Has a higher priority than blacklist (the files specified here will be exported even when included in the blacklist).
- Supports 3 targets (check below).
- If `export_all` is set to `false` and whitelist is not specified, an error will occur (the program won't know what files to include)

### blacklist
- Specifies files that won't be included in the export.
- Supports 3 targets (check below).
- Will be overriden by whitelist.

## Blacklist/Whitelist targets:
As a tip, check the export block structure above, or the whole [filemanifest.json](https://github.com/TheEnderek0/SourceModTools/blob/main/ContentBuilder/cfg/filemanifest.json) in the repository

### files
```json
"files": [
    "somefile.txt",
    "somefolder/another.exe",
    "<filepath>"
]
```
- This targets specific files. The path of the file is resolved as: `{workingdir}/{path}/<filepath>`, where:
  - `{workingdir}` is the working directory
  - `{path}` is the `path` parameter specified in this export block
  - `<filepath>` is the actual path in the `files` target

### folders
```json
"folders": [
    "somefolder",
    "materials/temp"
    "<folderpath>"
]
```
- This targets folders **and the subfolders of this folder**. The path is resolved the same as in the file target explained above.
  - As seen above you can also target folders within folders, given the example above the program will completely omit `temp` and `somefolder`

### filetypes
```json
"filetypes": [
    ".sus",
    ".temp"
]
```
- This targets files with the specified filetypes. It will target **all** of the detected files.

If you have any questions about this program, you can always open an issue.