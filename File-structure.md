In this section I'll try to explain about how the app is structured and what the different files do.

**app.js**

This is the main file that creates our todo list. It sets up a object called 'Todo' with a constructor function,   and all the files for the app then make up the properties of the object. It is considered good practice to name constructor functions with an upper-case first letter.

`function Todo(name) {`
		`this.storage = new app.Store(name);`
		`this.model = new app.Model(this.storage);`
		`this.template = new app.Template();`
		`this.view = new app.View(this.template);`
		`this.controller = new app.Controller(this.model, this.view);`
	`}`

The todo list is given a name: `var todo = new Todo('todos-vanillajs');` and then this function is called to render the view of the todo list: `function setView() {`
		`todo.controller.setView(document.location.hash);`
	`}`

**controller.js**

The controller file has all the functions needed to make the app work eg. a function to add a todo to the list: `self.view.bind('newTodo', function (title) {`
			`self.addItem(title);`
		`});`

Or a function to set how the view should look. For example if the user only wanted to show completed items on their list, they would click on the completed items button and this function would be called: `Controller.prototype.showCompleted = function () {`
		`var self = this;`
		`self.model.read({ completed: true }, function (data) {`
			`self.view.render('showEntries', data);`
		`});`
	`}; `

**helpers.js**

The helpers file handles the events from the app user and to know what is going on in the screen.

**model.js**
