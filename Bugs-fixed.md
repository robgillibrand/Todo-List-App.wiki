**Controller.js**

This: `self.view.bind('newTodo', function (title) {`
			`self.adddItem(title);`
		`});`

To this: `self.view.bind('newTodo', function (title) {`
			`self.addItem(title);`
		`});`

**Store.js**

This: `var newId = "";`
	    `var charset = "0123456789";`
	`for (var i = 0; i < 6; i++) {`
    `newId += charset.charAt(Math.floor(Math.random() * charset.length));`
          `}`
	    		 
To this: `var newId = "";`
	`newId += Date.now()`
	   
    