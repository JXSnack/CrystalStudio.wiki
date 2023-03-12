## Creating variables
Creating variables is pretty easy. In your `script.json` you can see `global_variables`. In `global_variables` you can add something like `"foo": 5`. In our case the variable name is "foo" and the value is 5. Ofcourse you can also do a string like this `"foo": "Hi, I'm a string!"`.

### Example
```json
"global_variables": {
	"foo": 5,
	"faa": "I'm a string!"
},
```

## Reading variables
Reading variables is actually easier than u think!\
If you want to see your variable in your game, you can (we will use "foo" as variable example) just do `{@foo}` (this works everywhere in the editor!).

You want to add and subtract from your variables? Check out [functions](https://github.com/JXSnack/CrystalStudio/wiki/Functions) and [doable](https://github.com/JXSnack/CrystalStudio/wiki/Doable)