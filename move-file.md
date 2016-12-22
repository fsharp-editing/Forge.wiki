    forge move file [--project <string>] [--name <string>] [--up] [--down]

Move file in project. 

### Options

* `--project [-p] <string>` - Project name.
* `--name [-n] <string>` - File name.
* `--up [-u]` - Moves file up.
* `--down [-d]` - Moves file down.

### Example

`forge move file -p src/SampleProj/SampleProj.fsproj -n src/SampleProj/App.config --down`