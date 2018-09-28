## Step 1: Fix the bugs

### Manual bug fixing. 

#### 1. *Problem:* New task can't be added. `js/controller.js` (line 95) 

> ~~Controller.prototype.adddItem~~

Fixed:

> Controller.prototype.addItem

#### 2.	*Problem:* potential conflict between duplicate IDs. `store.js` (line 83) 

```
// Generate an ID 
var newId = ""; 
var charset = "0123456789";

for (var i = 0; i < 6; i++) {
  newId += charset.charAt(Math.floor(Math.random() * charset.length));
}
 ```
Fixed:
> Code moved into else{} block and fixed checking if the ID assigned breviously
```
if(id){
  //...
}
else{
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
}
 ```
> Another way to fix for unique id could be:

`var newId = new Date().getTime();`

#### 3. *Problem:* Toggle all needs to be working by clicking on label as checkbox is hidden by css. `index.html` (line 16)
```
<input class="toggle-all" type="checkbox">
<label for="toggle-all">Mark all as complete</label>
```
Fixed:
```
<input id="toggle-all" class="toggle-all" type="checkbox">
<label for="toggle-all">Mark all as complete</label>
```