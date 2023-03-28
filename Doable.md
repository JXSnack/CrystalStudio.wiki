## What is "Doable"?
"Doable" in this case means things you can do (kind of like commands).

## Switch scene
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: 1\
> Description: Switch from scene to scene

**Example**
```json
["scene", 4]
```

## Add (math)
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: 1 (has to be a variable), 2\
> Description: /

**Examples**
```json
["add", "foo", 40]
["add", "foo", "blob"]
```

## Remove (subtract/math)
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: 1 (has to be a variable), 2\
> Description: /

**Examples**
```json
["remove", "foo", 22]
["remove", "foo", "blob"]
```

## Multiply (math)
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: 1 (has to be a variable), 2\
> Description: /

**Examples**
```json
["multiply", "foo", 22]
["multiply", "foo", "blob"]
```

## Divide (math)
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: 1 (has to be a variable), 2\
> Description: /

**Examples**
```json
["divide", "foo", 22]
["divide", "foo", "blob"]
```

## Function
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: none\
> Description: Call a function that you programmed

**Example**
```json
["function", "add_to_foo"]
```

## Log
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: none\
> Description: Log something (mostly used for debugging)

**Example**
```json
["log", "Hello! Variables are {@foo} times cooler than anything."]