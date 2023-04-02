## Creating a check

When you're in the `script.json` file, you can see a `checks` area. In that area you can write a check. In this example, the check will be called "foo_is_six". Checks will be checked every 200ms aka 0.2 seconds.

### Example
```json
"checks": {
	"foo_is_six": {
		"condition": [],
		"execute": [
			
		]
	}
}
```
In `condition` you can set a condition. In `execute` you can do anything that is in [doable](https://github.com/JXSnack/CrystalStudio/wiki/Doable). In our next example, we will check if variable "foo" has the value of 6, and we will execute going to scene 4. Of course you can put as many executes there as you want. We advise activating a [function](https://github.com/JXSnack/CrystalStudio/wiki/Functions), if it isn't just one thing that you want to do. **If you want to use variables in if statements or checks, put a `v:` infront of the variable!**

### Example
```json
"checks": {
	"foo_is_six": {
		"condition": ["v:foo", "is", 6],
		"execute": [
			["scene", 4]
		]
	}
}
```

## How conditions work
There are 6 types of conditions:
1. `is` or `==`: Only executes `execute` if condition is excactly what the next argument is
2. `is not`, `not` or `!=`: Only executes `execute` if condition is not what the next argument is
3. `greater than` or `>`: Only executes `execute` if condition is greater than the next argument
4. `less than` or `<`: Only executes `execute` if condition is less than the next argument
5. `greater or equal to` or `>=`: Only executes `execute` if condition is greater or equal to the next argument
6. `less or equal to` or `<=`: Only executes `execute` if condition is less or equal to the next argument