    forge remove project [--name <string>] [--project <string>]

Removes project reference to the project.

### Options

* `--name <string>` -  Path of project reference.
* `--project <string>` -  Project from which reference will be removed.

### Example
`forge remove project -n src/SampleProj/SampleProj.fsproj -p test/TestProj/TestProj.fsproj`
