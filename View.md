**view.js**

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

