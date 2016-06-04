# Documentation for Deck

Hi there! 

Deck is a "general-purpose" Matlab package. By general-purpose, I mean that it contains a lot of small functions you could have expected Matlab to have; 
so there's nothing heavy but there's a lot of it. 

Check out the index below, I've tried my best to group the different functions in an intuitive way, 
but all suggestions for improving this documentation are always welcome of course.

---

## [Messages](messages)

- `dk.println|dbprintln` Print formated messages with newline
- `dk.assert|reject` Error-throwing assertions
- `dk.wassert|wreject` Warning-printing assertions
- `dk.debug.*` Debugging

---

## [Structures](structures)

- `dk.set_field|get_field|rem_field` Manipulate the fields of a structure
- `dk.util.struct2cell` What you would expect `struct2cell` to do
- `dk.util.struct2vars` Turn the fields of a structure to variables in the calling scope
- `dk.util.structvals` Get the values of a structure
- `dk.util.structgrid|structarray` Create struct-arrays with specified fields
- `dk.util.repstruct` A convenient extension of `repmat` for struct-arrays
- `dk.util.mergestruct` Merge two structures (recursively or not)

---

## [Strings](strings)

- `dk.string.capfirst|capwords` Capitalise characters
- `dk.string.strip|lstrip|rstrip` Remove characters on the right and left
- `dk.string.singlespaces` Replace all spacings by a single space
- `dk.string.set_ext|rem_ext|rep_ext` Manipulate extensions
- `dk.string.to_uint` Extract unsigned integer from character

---

## [Objects](objects)

- `dk.obj.Array` Wrap around Matlab arrays
- `dk.obj.List` A Python-like list object
- `dk.obj.Reference` Create a reference to anything
- `dk.obj.Datastore` Save and load data from a folder
- `dk.obj.Compiler` Compile Mex files easily
- `dk.obj.kwArgs` Deal with key/value inputs

---

## [GUI related](gui)

- `dk.style`

---

## [Maths](maths)

- `dk.math.round`
- `dk.math.clamp`
- `dk.math.bsxdot`
- `dk.math.rescale`
- `dk.math.randperm`
- `dk.math.logspace|recspace`
- `dk.math.fit_plane`
- `dk.math.is_in_range`
- `dk.math.is_permutation`
- `dk.pairwise_differences`
- `dk.math.it.*` Information theory toolbox

Metric:

- `dk.rms`
- `dk.rmsd`
- `dk.math.norm_*`
- `dk.distance_matrix`

Value:

- `dk.math.cumedian`
- `dk.math.stats`
- `dk.math.extrema`
- `dk.math.local_extrema`

Derivative:

- `dk.math.deriv`
- `dk.math.deriv_sample`
- `dk.math.gradient`

Transform:

- `dk.math.foutier_transform`
- `dk.math.hilbert_inverse`
- `dk.math.huang_transform`

Matrix and vector:

- `dk.scale_cols|scale_rows` Scale the columns or rows of a matrix
- `dk.to_col to_row` Turn any array into a row or a column
- `dk.math.rotation.*` Rotation matrices

---

## [Time and date](time)

- `dk.time.dateid`
- `dk.time.datenum`
- `dk.time.datetime`
- `dk.time.seconds2duration|duration2string`
- `dk.time.sec2str`
- `dk.time.Timer`

---

## [Filesystem](filesystem)

- `dk.fs.File`
- `dk.fs.gets|puts`
- `dk.fs.realpath`
- `dk.fs.is_*`
- `dk.fs.list_*`
- `dk.fs.name_*`
- `dk.fs.InputFile|OutputFile`

---

## [Environment](environment)

- `dk.env.AbstractManager`
- `dk.env.Library|Runtime`
- `dk.env.ld_name`
- `dk.env.Path`
- `dk.env.home`
- `dk.env.hostname`
- `dk.env.computername`

---

## [Other](other)

- `dk.path` Path to the Deck folder
- `dk.pass` Input anything, does nothing
- `dk.forward` Forward inputs

Utilities:

- `dk.util.compare` Compare objects of any type
- `dk.util.nanreplace` Replace `NaN` elements in an array
- `dk.util.deal_vector` {TODO: handle all input cases (cell, vector, varargin)}
- `dk.util.func_*` TODO
- `dk.util.find_closest` Find closest match in an array {TODO: handle cells and arrays with custom comp function}
- `dk.util.imresample` Magnify an image without interpolation {TODO: rename immagnify?}
- `dk.util.gridfit` Find the height-length of a grid for a given number of elements
- `dk.util.bool2str` Get a string representation of boolean values
- `dk.util.var_size|byte_size` Find out the size of a variable or print a byte-size

Miscellaneous:

- `dk.util.email` Send an e-mail
- `dk.util.randhex` Generate a random hexadecimal sequence
- `dk.util.hlp_serialise|hlp_unserialise` Serialise/unserialise large native types
- `dk.util.dependencies` List the dependencies of a `.m` file
- `dk.util.print_as_cpp_array` Print an array in a way that can be copied to a C/C++ file
