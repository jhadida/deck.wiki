# Structures

Matlab [structures](http://uk.mathworks.com/help/matlab/structures.html) are data containers with named fields.
The methods of this submodule allow you to define, modify and transform these structures.

- [`dk.struct.set|get|rem`](#manip) Manipulate the fields of a structure
- `dk.struct.to_cell` What you would expect [`struct2cell`](https://uk.mathworks.com/help/matlab/ref/struct2cell.html) to do
- `dk.struct.to_vars` Turn the fields of a structure to variables in the calling scope
- `dk.struct.fields|values` Get the fields/values of a structure
- `dk.struct.grid|array` Create struct-arrays with specified fields
- `dk.struct.repeat` An equivalent of [`repmat`](https://uk.mathworks.com/help/matlab/ref/repmat.html) for struct-arrays
- `dk.struct.merge` Merge two structures (recursively or not)

---

## <a name="manip"/> `dk.struct.set|get|rem`

Example
