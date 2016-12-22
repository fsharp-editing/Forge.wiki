    forge list references [--project <string>] [--filter <string>] 

List reference from project.

### Options
* `-project [-p] <string>` - List the refrences in this project.
* `--filter <string>` - Filter list via fuzzy search for this string.

### Example

List all references in project:

`forge list references -p src/SampleProj/SampleProj.fsproj`

List references with filter (returns everything with an [edit distance](https://en.wikipedia.org/wiki/Edit_distance) of 5 or less):

` forge list references -p src/SampleProj/SampleProj.fsproj --filter System.*`
