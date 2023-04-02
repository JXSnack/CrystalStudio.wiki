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
Add a number:
```json
["add", "foo", 40]
```
Add a number from a variable:
```json
["add", "foo", "blob"]
```
Add a number from a function argument:
```json
["add", "foo", "AddAmount"]
```
You **cannot** add strings here. Only numeric variables to numeric variables or numeric arguments!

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
Remove from number:
```json
["remove", "foo", 40]
```
Remove from numeric variable:
```json
["remove", "foo", "blob"]
```
Remove from a numeric function argument:
```json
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
Multiply a number:
```json
["multiply", "foo", 40]
```
Multiply a numeric variable:
```json
["multiply", "foo", "blob"]
```
Multiply a numeric function argument:
```json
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
Divide from a number:
```json
["divide", "foo", 40]
```
Divide form a numeric variable:
```json
["divide", "foo", "blob"]
```
Divide from a numeric function argument:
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