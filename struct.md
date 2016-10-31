# Structures

Matlab [structures](http://uk.mathworks.com/help/matlab/structures.html) are data containers with named fields.
The methods of this submodule allow you to define, modify and transform these structures.

- [`dk.struct.set|get|rem`](#manip) Manipulate the fields of a structure
- [`dk.struct.to_cell`](#to_cell) What you would expect [`struct2cell`](https://uk.mathworks.com/help/matlab/ref/struct2cell.html) to do
- [`dk.struct.to_vars`](#to_vars) Turn the fields of a structure to variables in the calling scope
- [`dk.struct.fields|values`](#fieldval) Get the fields/values of a structure
- [`dk.struct.grid|array`](#grid) Create struct-arrays with specified fields
- [`dk.struct.repeat`](#repeat) An equivalent of [`repmat`](https://uk.mathworks.com/help/matlab/ref/repmat.html) for struct-arrays
- [`dk.struct.merge`](#merge) Merge two structures (recursively or not)

---

### <a name="manip"/> `dk.struct.set|get|rem`

Signatures:
```
    s = dk.struct.set( s, field, value, overwrite=false )
    v = dk.struct.get( s, field, default )
    s = dk.struct.rem( s, varargin )
```

These methods apply to both scalar strutures and struct-arrays.

Example:
```matlab
% 2x3 struct-array with fields 'a', 'b' and 'c'
s = dk.struct.repeat( {'a','b'}, [2 3] )

% field 'b' already exists, so this won't do anything
t = dk.struct.set( s, 'b', 10:10:60 ); {t.b}

% we need to authorise overwrite
t = dk.struct.set( s, 'b', 10:10:60, true ); {t.b}

% field 'c' is undefined
v = dk.struct.get( t, 'c', [0,1] ) % 2x3 cell repeating default value [0,1]
v = dk.struct.get( t, 'c' ) % throws an error

% field 'b' exists
v = dk.struct.get( t, 'b' ) % 2x3 cell with field values

% remove field 'a', but don't throw an error because 'c' is undefined
u = dk.struct.rem( t, 'c', 'a' )
```



### <a name="to_cell"/> `dk.struct.to_cell`

Text goes here



### <a name="to_vars"/> `dk.struct.to_vars`

Text goes here



### <a name="fieldval"/> `dk.struct.fields|values`

Text goes here



### <a name="grid"/> `dk.struct.grid|array`

Text goes here



### <a name="repeat"/> `dk.struct.repeat`

Text goes here



### <a name="merge"/> `dk.struct.merge`

Text goes here
