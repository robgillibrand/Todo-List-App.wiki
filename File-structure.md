In this section I'll try to explain about how the app is structured and what the different files do.

**app.js**

This is the main file that creates our todo list. It sets up a object with a constructor function called 'Todo' where all the files are called. It is considered good practice to name constructor functions with an upper-case first letter.

`function Todo(name) {`
		`this.storage = new app.Store(name);`
		`this.model = new app.Model(this.storage);`
		`this.template = new app.Template();`
		`this.view = new app.View(this.template);`
		`this.controller = new app.Controller(this.model, this.view);`
	`}`