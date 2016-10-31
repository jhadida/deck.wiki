# Structures

Matlab [structures](http://uk.mathworks.com/help/matlab/structures.html) are associative data containers mapping a field name (string) to a value (any).
The methods of this submodule allow you to define, modify and transform these structures.

- [`dk.struct.repeat`](#repeat) An adaptation of [`repmat`](https://uk.mathworks.com/help/matlab/ref/repmat.html) for structures
- [`dk.struct.grid|array`](#grid) Create struct-arrays with specified fields
- [`dk.struct.set|get|rem`](#manip) Manipulate the fields of a structure
- [`dk.struct.fields|values`](#fieldval) Get the fields/values of a structure
- [`dk.struct.merge`](#merge) Merge two structures (recursively or not)
- [`dk.struct.to_cell`](#to_cell) What I would expect [`struct2cell`](https://uk.mathworks.com/help/matlab/ref/struct2cell.html) to do
- [`dk.struct.to_vars`](#to_vars) Turn the fields of a structure to variables in the calling scope

---

### <a name="repeat"/> `dk.struct.repeat`

An adaptation of [`repmat`](https://uk.mathworks.com/help/matlab/ref/repmat.html) for structures. Convenient to allocate empty struct-arrays with predefined fields.

Signature:
```
    s = dk.struct.repeat( fields, varargin )
```

Example:
```matlab
dk.struct.repeat( {}, [2,3,4] ) % 2x3x4 struct-array with no field
dk.struct.repeat( {'single'}, [1,2] ) % fields must be a cell, even for a single field
dk.struct.repeat( {'field1','field2'}, [2,3] ) % multiple fields without repeat
```

---

### <a name="grid"/> `dk.struct.grid|array`

These two methods extend the previous `dk.struct.repeat` by allowing the user to allocate _and_ initialise struct-arrays.

Signatures:
```
    s = dk.struct.array( field1, values, field2, ... )
    s = dk.struct.grid( rowfield, rowvals, colfield, colvals )
```

First, the method `dk.struct.array` allows you to define an arbitrary number of fields, and an arbitrary number of elements. The output will always be a _column vector_ of structures, which can subsequently be reshaped as desired. For example:
```matlab
% allocate and initialise a 2x3 struct-array
s = dk.struct.array( 'foo.bar', 1:6, 'baz', {[0 1], 'hello', struct(), [], {}, NaN} );
s = reshape(s,[2 3]);
```

Note that the field `foo.bar` contains a subfield; this means that each element of the struct-array `s` will be a structure with fields `foo` and `baz`, and that the field `foo` will itself contain a structure with a single field `bar`.

Note also that for both fields `foo.bar` and `baz`, the following argument is either a cell-array or an array, but they _must_ contain the same number of elements, which corresponds to the length of the output struct-column.


The method `dk.struct.grid` is slightly more complicated. It only allows struct-matrices to be defined (row and column names/values only), but this time the ouput structure corresponds to an "outer-product" of a struct-column (with the specified row values) and a struct-row (with the column values). For example:
```matlab
% allocate and initialise a 3x4 struct-array
dk.struct.grid( 'row.foo', {'a','b','c'}, 'col', 10:10:40 )
```

Note that each element in the output 3x4 struct-matrix is a structure with fields `row` and `col`. Here again, you can specify subfields in either name, so the field `row` in each structure is itself a structure with field `foo`.

The values are assigned differently here; for example in the second column (of size 3x1), the field `col` of each structure will contain the value 20, while the subfield `row.foo` will be assigned values `{'a','b','c'}` in order. Similarly in the third row, all subfields `row.foo` will now contain the same value `c`, while the field `col` will be assigned values `[10,20,30,40]` in order.

---

### <a name="manip"/> `dk.struct.set|get|rem`

These methods apply to both scalar strutures and struct-arrays.

Signatures:
```
    s = dk.struct.set( s, field, value, overwrite=false )
    v = dk.struct.get( s, field, default )
    s = dk.struct.rem( s, varargin )
```

Example:
```matlab
% 2x3 struct-array with single field 'a'
s = dk.struct.repeat( {'a'}, [2 3] )

% field 'b' is added with values 0
s = dk.struct.set( s, 'b', 0 ); {s.b}

% field 'b' already exists, so this won't do anything
t = dk.struct.set( s, 'b', 10:10:60 ); {t.b}

% we need to authorise overwrite
t = dk.struct.set( s, 'b', 10:10:60, true ); {t.b}

% field 'c' is undefined
v = dk.struct.get( t, 'c', [0,1] ) % 2x3 cell repeating default value [0,1]
v = dk.struct.get( t, 'c' ) % throws an error

% field 'b' exists
v = dk.struct.get( t, 'b' ) % 2x3 cell with field values

% remove field 'a', but don't throw an error about 'c' being undefined
u = dk.struct.rem( t, 'c', 'a' )
```

---

### <a name="fieldval"/> `dk.struct.fields|values`

Extract the fields and values from a scalar structure or struct-array.

Signatures:
```
    f = dk.struct.fields( s )
    v = dk.struct.values( s )
```

Example:
```matlab
% create 2x3 struct-array
s = dk.struct.array( 'a', 1:6, 'b', 10:10:60 );
s = reshape( s, [2,3] );

% fields is just an alias for fieldnames
f = dk.struct.fields(s)

% values returns a NxF cell-array where
%   N is the number of structures
%   F is the number of fields
v = dk.struct.values(s)
```

---

### <a name="merge"/> `dk.struct.merge`

Text goes here


---

### <a name="to_cell"/> `dk.struct.to_cell`

Does what I would expect [`struct2cell`](https://uk.mathworks.com/help/matlab/ref/struct2cell.html) to do; it builds a cell `{ field1, value1, field2, ... }` from a scalar structure `struct( 'field1', value1, 'field2', ... )`.
Note that this function only supports **scalar** structures (no struct-array).

Signature:
```
    c = dk.struct.to_cell( s, recursive=false )
```

Example:
```matlab
s = struct( 'a', 1, 'b', struct('aa',[],'bb',0) )
dk.struct.to_cell(s) % non-recursive by default
dk.struct.to_cell(s,true)
```

---

### <a name="to_vars"/> `dk.struct.to_vars`

Define the fields of a named structure as variables in the calling function (or console).

Signature:
```
    varargout = dk.struct.to_vars( s, varname_handle )
```

Example:
```matlab
clear foo bar
s = struct('foo',1,'bar','baz');
dk.struct.to_vars(s); {foo,bar}

% If an output is required, a string is returned with the commands to define each variable, but it is not evaluated.
% The additional function handle allows to edit variable names.
cmd = dk.struct.to_vars( s, @(x) ['tmp_' x] ) % 'tmp_foo=s.foo; tmp_bar=s.bar;'
```
