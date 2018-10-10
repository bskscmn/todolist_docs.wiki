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
