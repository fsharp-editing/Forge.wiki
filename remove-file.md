    forge remove file [--project <string>] [--solution <string>] [--name <string>]

Removes file from project or solution.

### Options

* `--project [-p] <string>` - Project from which file will be removed
* `--solution [-s] <string>` - Solution from which file will be removed
* `--name [-n] <string>` - File name

### Example
`forge remove file -p src/SampleProj/SampleProj.fsproj -n src/SampleProj/SampleFile.fs`
