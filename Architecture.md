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


