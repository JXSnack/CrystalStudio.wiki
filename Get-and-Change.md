You will use get and change almost every time! For example when you have an input field.

# Get
You cannot use variables or function arguments in get!
You can get from:
 - Button
    - Link
    - Text
 - Input field
    - Label
    - Value

## Syntax
```
["get", <scene id: int>, <element id: int>, "<what to get>", "<save as>"]
```

## Examples
Here's an example on how to get the button link from element 1 at scene 1. We will save the link to a variable called `button_link`. You can ofcourse do your own variable name, or use an already existing one!
```json
["get", 0, 0, "link", "button_link"]
```
As you just saw, scene counting and button counting starts at 0.

Now a common example. You will use this every single time if you use input fields. In our case the input field is the 3rd element, so we will get element 2, since we count from 0.
```json
["get", 0, 2, "value", "player_name"]
```
Now, you want to show the player name on a button or scene title. That's where you will need the `change` command.

# Change
You can *sometimes* use variables and function arguments in change!
You can change:
 - Button
    - Link
    - Text
 - Input field
    - Label
    - Value
 - Title
    - Text

## Syntax
```
["change", <scene id: int>, <element id: int/str>, "<what to change>", "<new value (supports func args and vars)>"]
```

## Examples
In this example, we will change the button text of the first element (we start counting at 0, so it's element 0) to update the amount of foo that the person has.
```json
["change", 0, 0, "text", "Click me to add more foo. Current amount of foo: {@foo}, adds: {arg:AddAmount}"]
```

Now another common example: changing the scene title of the first scene (scene 0)!
```json
["change", 0, "title", "text", "{@player_name} has {@foo} foo!"]
```

## Why?
You might be asking, why you'd need to have a change command, if you can just use variables in the editor.\
Here's our reasoning:
 - Function arguments: it is now possible to have on (for example) button texts
 - Updating of variables: since the `1.3.0` update, there is a major change in the code, that is needed for input fields. This change sadly has the side effects of variables not updating. This is why you have to update the titles, button texts and input fields manually now.