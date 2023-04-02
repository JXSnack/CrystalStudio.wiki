## What is "Doable"?
"Doable" in this case means things you can do (kind of like commands).

## Switch scene
> Supported in builders: JavaScript/Web application\
> Description: Switch from scene to scene\
> Supports function arguments: yes\
> Supports variables: yes

**Syntax**
```
["scene", <scene id>]
```

**Examples**\
Normal:
```json
["scene", 4]
```
Variables:
```json
["scene", "variable_name"]
```
Arguments:
```json
["scene", "ArgumentName"]
```

## Set (variables)
> Supported in builders: JavaScript/Web application\
> Description: Set variables to a completely new value\
> Supports function arguments: yes\
> Supports variables: yes

**Syntax**
```
["set", "<variable name>", <new value>]
```

**Example**
Set new string:
```json
["set", "foo", "The new foo value!"]
```
Set new number:
```json
["set", "foo", 4]
```

## Add (math)
> Supported in builders: JavaScript/Web application\
> Description: /\
> Supports function arguments: yes\
> Supports variables: yes

**Syntax**
```
["add", "<what variable>", "<what should be added>"]
```

**Examples**
```json
["add", "foo", 40]
["add", "foo", "blob"]
["add", "foo", "AddAmount"]
```
You **cannot** add strings here. Only numeric variables to numeric variables or arguments!

## Remove (subtract/math)
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: 1 (has to be a variable), 2\
> Description: /\
> Supports function arguments: yes\
> Supports variables: yes

**Syntax**
```
["remove", "<what variable>", "<what should be removed>"]
```

**Examples**
```json
["remove", "foo", 40]
["remove", "foo", "blob"]
["remove", "foo", "AddAmount"]
```

## Multiply (math)
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: 1 (has to be a variable), 2\
> Description: /\
> Supports function arguments: yes\
> Supports variables: yes

**Syntax**
```
["multiply", "<what variable>", "<what should be multiplied>"]
```

**Examples**
```json
["multiply", "foo", 40]
["multiply", "foo", "blob"]
["multiply", "foo", "AddAmount"]
```

## Divide (math)
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: 1 (has to be a variable), 2\
> Description: /\
> Supports function arguments: yes\
> Supports variables: yes

**Syntax**
```
["divide", "<what variable>", "<what should be divided>"]
```

**Examples**
```json
["divide", "foo", 40]
["divide", "foo", "blob"]
["divide", "foo", "AddAmount"]
```

## Function
> Supported in builders: JavaScript/Web application\
> Argument ids supporting variables: none\
> Description: Call a function that you programmed
> Supports function arguments: no\
> Supports variables: no

**Syntax**
```
["function", "<function name>"]
```

**Example**
```json
["function", "add_to_foo"]
```

## Log
> Supported in builders: JavaScript/Web application\
> Description: Log something (mostly used for debugging)
> Supports function arguments: yes\
> Supports variables: yes

**Syntax**
```
["log", "<text>"]
```

**Example**
```json
["log", "Hello! Variables are {@foo} times cooler than anything. Also {arg:Blob} is pretty cool!"]
```

## Get
More info: [here](https://github.com/JXSnack/CrystalStudio/wiki/Get-and-Change)

## Change
More info: [here](https://github.com/JXSnack/CrystalStudio/wiki/Get-and-Change)