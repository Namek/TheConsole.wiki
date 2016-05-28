## Module placement

Modules are detected when there is `package.json` or `index.js` file in a subfolder. In such situation all other `.js` files are ignored as a single-file scripts and it's up to module implementor to load other files or modules.

## Module definition

**Full** module definition:

```
module.exports = {
	onload: function() { },
	onunload: function() { },
	commands: { },

completeArgument: function(arg) { }

	// REPL
	commandLineHandler: {
		initContext: function() { },
		handleCompletion: function(input) { },
		handleExecution: function(input, utils, context) { },
		dispose: function() { }
	}	
}
```

note that every part (`onload`, `onunload`, `commands`, `completeArgument`, `commandLineHandler`) is optional.

[> Read a blogpost about example `filesystem` module](http://www.namekdev.net/2016/05/modules-in-the-console-filesystem-module-as-an-example/).

Other blogposts about implementing Modules:

http://www.namekdev.net/2016/04/the-state-of-importing-node-js-modules-into-java/

http://www.namekdev.net/2016/04/modules-in-the-console-take-one/

http://www.namekdev.net/2016/04/modules-in-the-console-take-two-reload/


## Argument/input/path completion

http://www.namekdev.net/2016/05/argument-completion-for-commands-in-the-console/

## Command Line Handler a.k.a. REPL

http://www.namekdev.net/2016/04/repl-or-even-better/ - before implementation
http://www.namekdev.net/2016/05/scriptable-repl-in-the-console/ - after