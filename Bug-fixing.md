# **Bugs**

* ### **controller.js line 95**

`Controller.prototype.adddItem = function (title)`

There was a typo in addItem that cracked the newTodo function on line 16 (unresolved). This bug didn't allow to create the addItem object.


* ### **store.js line 84**

  `var newId = "";`

  `var newId = Date.now();`

The Date.now() method can be used to generate unique random numbers if there is a 1-millisecond difference in the function call. This fix should prevent possible duplicated IDs.
 
Reference:

*[Create a unique number with javascript time](https://stackoverflow.com/questions/8012002/create-a-unique-number-with-javascript-time)

*[Building an Awesome Todo List App in React](https://www.kirupa.com/react/simple_todo_app_react.htm)


* ### **index.html line 16**

`<input class="toggle-all" id="toggle-all" type="checkbox">`

A missing id from the toggle-all checkbox made impossible to select items from the list.
Adding the missing id solved the problem. 