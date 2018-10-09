## Architecture

The app are based on Vanilla JavaScript MVC (Model–View–Controller) pattern. 

![MVC](https://github.com/bskscmn/todolist_docs/blob/master/documents/MVC-Process.png?raw=true)

* The model is the central component of the pattern. It is the application's dynamic data structure, independent of the user interface. It directly manages the data, logic and rules of the application.
* A view can be any output representation of information, such as a chart or a diagram. Multiple views of the same information are possible, such as a bar chart for management and a tabular view for accountants.
* The third part or section, the controller, accepts input and converts it to commands for the model or view.

Source: [Wikipedia](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)

**Folders**
* `js` contains source files of the javascript
* `test` contains Jasmine unit test files.
* `node_modules` contains integrated modules such as jasmine (unit testing) and todomvc (MVC framework).

**Main Javascript Files**

* `js/app.js` sets up a new Todo list.
* `js/controller.js` specifies the interactions between the view and the model.
* `js/model.js` defines data management methods
* `js/view.js` defines data displaying methods
* `js/template.js` returns a predefined template.
* `js/store.js` create a storage space on the client host.

### App

**App.js** file encloses all the modules and sets up a brand new Todo list. 

It takes string parameter 'name', the name of new to do list, creates app giving a name 'todos-vanillajs' that would be the name of the storage and then sets the view takin the anchor part of the URL

```
	function Todo(name) {
		this.storage = new app.Store(name);
		this.model = new app.Model(this.storage);
		this.template = new app.Template();
		this.view = new app.View(this.template);
		this.controller = new app.Controller(this.model, this.view);
	}

	var todo = new Todo('todos-vanillajs');

	function setView() {
		todo.controller.setView(document.location.hash);
	}
	$on(window, 'load', setView);
	$on(window, 'hashchange', setView);
})();
```

### Model

Creates a new Model instance and hooks up the storage taking object parameter 'storage'.

Let's see methods of the model for CRUD operations

**create** 

Creates a new todo model 

* @param {string} [title] The title of the task

* @param {function} [callback] The callback to fire after the model is created

```
	Model.prototype.create = function (title, callback) {
		title = title || '';
		callback = callback || function () {};

		var newItem = {
			title: title.trim(),
			completed: false
		};

		this.storage.save(newItem, callback);
	};
```
**read**

Finds and returns a model in storage. If no query is given it'll simply return everything. If you pass in a string or number it'll look that up as the ID of the model to find. Lastly, you can pass it an object to match against.
* @param {string|number|object} [query] A query to match models against
* @param {function} [callback] The callback to fire after the model is found

> @example

> model.read(1, func); // Will find the model with an ID of 1

> model.read('1'); // Same as above

> //Below will find a model with foo equalling bar and hello equalling world.

> model.read({ foo: 'bar', hello: 'world' });
	
	Model.prototype.read = function (query, callback) {
		var queryType = typeof query;
		callback = callback || function () {};

		if (queryType === 'function') {
			callback = query;
			return this.storage.findAll(callback);
		} else if (queryType === 'string' || queryType === 'number') {
			query = parseInt(query, 10);
			this.storage.find({ id: query }, callback);
		} else {
			this.storage.find(query, callback);
		}
	};

**update**

Updates a model by giving it an ID, data to update, and a callback to fire when the update is complete.
	 * @param {number} id The id of the model to update
	 * @param {object} data The properties to update and their new value
	 * @param {function} callback The callback to fire when the update is complete.
```
	Model.prototype.update = function (id, data, callback) {
		this.storage.save(data, callback, id);
	};
```
**remove**

Removes a model from storage
	 * @param {number} id The ID of the model to remove
	 * @param {function} callback The callback to fire when the removal is complete.
	
```
	Model.prototype.remove = function (id, callback) {
		this.storage.remove(id, callback);
	};
```

**removeAll**

Will remove ALL data from storage.
	
* @param {function} callback The callback to fire when the storage is wiped.

```
	Model.prototype.removeAll = function (callback) {
		this.storage.drop(callback);
	};
```

**getCount**

Returns a count of all todos
	
```
	Model.prototype.getCount = function (callback) {
		var todos = {
			active: 0,
			completed: 0,
			total: 0
		};

		this.storage.findAll(function (data) {
			data.forEach(function (todo) {
				if (todo.completed) {
					todos.completed++;
				} else {
					todos.active++;
				}

				todos.total++;
			});
			callback(todos);
		});
	};
```
### View

 View that abstracts away the browser's DOM completely. 

```
	function View(template) {
		this.template = template;

		this.ENTER_KEY = 13;
		this.ESCAPE_KEY = 27;

		this.$todoList = qs('.todo-list');
		this.$todoItemCounter = qs('.todo-count');
		this.$clearCompleted = qs('.clear-completed');
		this.$main = qs('.main');
		this.$footer = qs('.footer');
		this.$toggleAll = qs('.toggle-all');
		this.$newTodo = qs('.new-todo');
	}
```

It has two simple entry points:
	     
* **render(command, parameterObject)**   Renders the given command with the options
	   

```
View.prototype.render = function (viewCmd, parameter) {
	var self = this;
	var viewCommands = {
		showEntries: function () {
			self.$todoList.innerHTML = self.template.show(parameter);
		},
		removeItem: function () {
			self._removeItem(parameter);
		},
		updateElementCount: function () {
			self.$todoItemCounter.innerHTML = self.template.itemCounter(parameter);
		},
		clearCompletedButton: function () {
			self._clearCompletedButton(parameter.completed, parameter.visible);
		},
		contentBlockVisibility: function () {
			self.$main.style.display = self.$footer.style.display = parameter.visible ? 'block' : 'none';
		},
		toggleAll: function () {
			self.$toggleAll.checked = parameter.checked;
		},
		setFilter: function () {
			self._setFilter(parameter);
		},
		clearNewTodo: function () {
			self.$newTodo.value = '';
		},
		elementComplete: function () {
			self._elementComplete(parameter.id, parameter.completed);
		},
		editItem: function () {
			self._editItem(parameter.id, parameter.title);
		},
		editItemDone: function () {
			self._editItemDone(parameter.id, parameter.title);
		}
	};

	viewCommands[viewCmd]();
};
```


* **bind(eventName, handler)**   Takes a todo application event and registers the handler


```
View.prototype.bind = function (event, handler) {
	var self = this;
	if (event === 'newTodo') {
		$on(self.$newTodo, 'change', function () {
			handler(self.$newTodo.value);
		});

	} else if (event === 'removeCompleted') {
		$on(self.$clearCompleted, 'click', function () {
			handler();
		});

	} else if (event === 'toggleAll') {
		$on(self.$toggleAll, 'click', function () {
			handler({completed: this.checked});
		});

	} else if (event === 'itemEdit') {
		$delegate(self.$todoList, 'li label', 'dblclick', function () {
			handler({id: self._itemId(this)});
		});

	} else if (event === 'itemRemove') {
		$delegate(self.$todoList, '.destroy', 'click', function () {
			handler({id: self._itemId(this)});
		});

	} else if (event === 'itemToggle') {
		$delegate(self.$todoList, '.toggle', 'click', function () {
			handler({
				id: self._itemId(this),
				completed: this.checked
			});
		});

	} else if (event === 'itemEditDone') {
		self._bindItemEditDone(handler);

	} else if (event === 'itemEditCancel') {
		self._bindItemEditCancel(handler);
	}
};
```	

### Controller