# Strings

The methods in this module involve arrays of characters.

- [`dk.str.Template`](#Template) Python-like string template
- [`dk.str.capfirst|capwords`](#caps) Capitalise characters
- [`dk.str.singlespaces`](#spaces) Replace all spacings by a single space
- [`dk.str.strip|lstrip|rstrip`](#strip) Remove characters on the right and left
- [`dk.str.set_ext|rem_ext|rep_ext`](#ext) Manipulate extensions
- [`dk.str.to_substruct`](#to_substruct) Convert string to [substruct](https://uk.mathworks.com/help/matlab/ref/substruct.html)
- [`dk.str.to_uint`](#to_uint) Extract unsigned integer from character

---

### <a name="Template"/> `dk.struct.Template`

This Matlab class allows to you to define [python-like](https://docs.python.org/2/library/string.html#template-strings) string templates.

A string template is a string which contains _named placeholders_ written as `${name}`. These placeholders can be substituded with values of your choice, to produce a so-called interpolated string, by providing `Name, Value` pairs with corresponding fieldnames. For example:
```matlab
tpl = dk.str.Template('Hello ${name}!'); % create template from a string
disp(tpl.substitute( 'name', 'World' ));
```

One of the advantages of template strings is that they can be reused with different interpolations:
```matlab
tpl = dk.str.Template('The ${animal} sounds like: "${noise}"');
disp(tpl.substitute( 'animal', 'cat', 'noise', 'meow' ));
disp(tpl.substitute( 'animal', 'dog', 'noise', 'woof' ));
```

Of course, if there are many placeholders, you can pass a structure instead:
```matlab
disp(tpl.substitute(struct( 'animal', 'dog', 'other', 'alien' ))); % this also works
```
and as you can see, the substitution can be only partial, and passing fields which are not placeholders does not cause any error.

If you want to ensure the substitution assigns all placeholders, and that all input fieldnames are used, you can set the member property `tpl.strict = true;` prior to substitution. You can also list all the placeholders found in the text using the method `names = tpl.placeholders();`.

Finally, you can bind a template string to a file by calling `tpl = dk.str.Template( filename, true );`, instead of passing a string in input as we did previously.

Methods:
```
    tpl.clear() % reset object
    tpl.assign( text, isfilename=false ) % assign template string
    names = tpl.placeholders() % find placeholders in the text
    text  = tpl.substitute(varargin) % substitute and return interpolated string

```

---

### <a name="caps"/> `dk.str.capfirst|capwords`

---

### <a name="spaces"/> `dk.str.singlespaces`

---

### <a name="strip"/> `dk.str.strip|lstrip|rstrip`

---

### <a name="ext"/> `dk.str.set_ext|rem_ext|rep_ext`

---

### <a name="to_substruct"/> `dk.str.to_substruct`

---

### <a name="to_uint"/> `dk.str.to_uint`
