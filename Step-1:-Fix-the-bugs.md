## Step 1: Fix the bugs

### Manual bug fixing. 

#### 1. `js/controller.js` (line 95)

> ~~Controller.prototype.adddItem~~

Fixed:

> Controller.prototype.addItem

#### 2.	`store.js` (line 83)

```
// Generate an ID 
var newId = ""; 
var charset = "0123456789";

for (var i = 0; i < 6; i++) {
  newId += charset.charAt(Math.floor(Math.random() * charset.length));
}
 ```
Fixed:
```
// Generate an ID checking if it is unique
var newId = ""; 
var charset = "0123456789";

var duplicatedID = true;

while (duplicatedID){
  for (var i = 0; i < 6; i++) {
    newId += charset.charAt(Math.floor(Math.random() * charset.length));
  }
  duplicatedID = false;
  for (var i = 0; i < todos.length; i++) {
    if (todos[i].id == newId) {
      duplicatedID = true;
    }
  }
}
 ```
Another fix for unique id could be:

`var newId = new Date().getTime();`

#### 3. `index.html` (line 16);
```
<input class="toggle-all" type="checkbox">
<label for="toggle-all">Mark all as complete</label>
```
Fixed:
```
<input id="toggle-all" class="toggle-all" type="checkbox">
<label for="toggle-all">Mark all as complete</label>
```