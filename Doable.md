## What is "Doable"?
"Doable" in this case means things you can do (kind of like commands).

## Switch scene
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: 1
> Description: Switch from scene to scene

**Example**
```json
["scene", 4]
```

## Add (math)
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: 1 (has to be a variable)\
> Description: /

**Examples**
```json
["add", "foo", 40]
["add", "foo", "blob"]
```

## Remove (subtract/math)
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: 1 (has to be a variable)\
> Description: /

**Examples**
```json
["remove", "foo", 22]
["remove", "foo", "blob"]
```

## Function
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: none\
> Description: Call a function that you programmed

**Example**
```json
["function", "add_to_foo"]
```
