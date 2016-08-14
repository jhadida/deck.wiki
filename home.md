# Documentation for Deck

Deck is a "general-purpose" Matlab package. By general-purpose, I mean that it contains some functions you could have expected Matlab to have, and some others which extend Matlab's features, eg for interactive graphics, structure manipulations or managing computations on a cluster. So there is nothing too heavy but there's a lot of it. 

Check out the index below, I tried to group the different functions in an intuitive way, but suggestions for improvement are always welcome of course.


definition
: example

---

## [Structures](struct)

---

## [Strings](string)


---

## [Objects](object)



---

## [Mex utils](mex)



---

## [GUI related](gui)



---

## [Maths](maths)


---

## [Matrices](matrix)



---

## [Time and date](time)



---

## [Filesystem](filesystem)



---

## [Environment](environment)



---

## [MapReduce](mapred)



---

## [Other](other)

Utilities:

- `dk.util.deal_vector` {TODO: handle all input cases (cell, vector, varargin)}
- `dk.util.bool2string` Get a string representation of boolean values
- `dk.util.var_size|byte_size` Find out the size of a variable or print a byte-size
- `dk.util.swap`

- `dk.util.func_*` TODO
- `dk.util.array2cpp` Print an array in a way that can be copied to a C/C++ file
- `dk.util.array2string` Used by `dk.to_string`  
- `dk.util.imresample` Magnify an image without interpolation {TODO: rename immagnify?}
- `dk.util.gridfit` Find the height-length of a grid for a given number of elements

Miscellaneous:

- `dk.json.*` Read/write JSON files
- `dk.util.hlp_serialise|hlp_unserialise` Serialise/unserialise large native types
- `dk.util.email` Send an e-mail
- `dk.util.init_parpool`
- `dk.util.dependencies` List the dependencies of a `.m` file
