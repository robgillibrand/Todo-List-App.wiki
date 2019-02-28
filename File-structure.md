In this section I'll try to explain about how the App is structured and what the different files do.


# MVC pattern overview

The code is based on **MVC architecture (Model-View-Controller)**. 

![Screenshot of MVC Diagram](https://github.com/robgillibrand/Todo-List-App/blob/master/Images/Screen%20Shot%20MVC%20Diagram.png)

**Controller**

The controller is the decision maker and the glue between the model and view. The controller updates the view when the model changes. It also adds event listeners to the view and updates the model when the user manipulates the view.

**View**

View is what's presented to the users and how users interact with the app. The view is made with HTML, CSS, JavaScript and often templates. This part of the App has access to the DOM.

**Model**

Model is where the application’s data objects are stored. The model doesn’t know anything about views and controllers. When a model changes, typically it will notify its observers that a change has occurred.


# File overview

**index.html**

Index.html is the homepage of the app and brings together all the building blocks of the app - eg. css for styling the page.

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

The helpers file handles the events from the app user and is used to know what is going on in the screen.

**model.js**

This file has functions to handle the input from the user to retrieve, edit and delete data from storage. This function for example, will remove all data from the local storage: `Model.prototype.removeAll = function (callback) {`
		`this.storage.drop(callback);`
	`};`

**store.js**

This file contains functions that handle the data in the store. This function will remove an item or todo from the store based on the id number: `Store.prototype.remove = function (id, callback) {`
		`var data = JSON.parse(localStorage[this._dbName]);`
		`var todos = data.todos;`
		`var todoId;`
		
		for (var i = 0; i < todos.length; i++) {
			if (todos[i].id == id) {
				todoId = todos[i].id;
			}
		}

		for (var i = 0; i < todos.length; i++) {
			if (todos[i].id == todoId) {
				todos.splice(i, 1);
			}
		}

		localStorage[this._dbName] = JSON.stringify(data);
		callback.call(this, todos);
	};

**template.js**

In the template file, templates are set up for updating the index.html file. This function loops through the data to see how many of the tasks in the todo list have been checked or completed so the display can be instantly updated: `Template.prototype.show = function (data) {`
		`var i, l;`
		`var view = '';`

		for (i = 0, l = data.length; i < l; i++) {
			var template = this.defaultTemplate;
			var completed = '';
			var checked = '';

			if (data[i].completed) {
				completed = 'completed';
				checked = 'checked';
			}

			template = template.replace('{{id}}', data[i].id);
			template = template.replace('{{title}}', escape(data[i].title));
			template = template.replace('{{completed}}', completed);
			template = template.replace('{{checked}}', checked);

			view = view + template;
		}

		return view;
	};  

**view.js**

The file view.js reacts to events on the screen and re-renders accordingly. This function updates the todos count after a todo has been added or deleted: `updateElementCount: function () {`
				`self.$todoItemCounter.innerHTML = self.template.itemCounter(parameter);`
			`},`
 