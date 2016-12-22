    forge list files [--project <string>] [--filter <string>] 

List files from project.

### Options
* `-project [-p] <string>` - List the files in this project.
* `--filter <string>` - Filter list via fuzzy search for this string.

### Example

All files in project:

`forge list files -p src/SampleProj/SampleProj.fsproj`

Files with filter (returns everything with an [edit distance](https://en.wikipedia.org/wiki/Edit_distance) of 5 or less):

`forge list files -p src/SampleProj/SampleProj.fsproj --filter Sample.fs`
