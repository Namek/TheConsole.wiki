# REPL: JavaScript

This REPL simply takes the input, evaluates it as JavaScript code and prints output.

```js
module.exports.commandLineHandler: {
	handleExecution: function(input, utils) {
		this.context.output.addInputEntry(input)
		this.context.output.addTextEntry("" + eval(input))
	}
}
```
