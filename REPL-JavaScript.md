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

Please note, that The Console doesn't need this custom module defining a JavaScript REPL to evaluate JavaScript. By default, if The Console doesn't understand given command it tries to evaluate given input as JavaScript.