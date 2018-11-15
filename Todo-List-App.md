

# to-do-list
The to-do-list app is designed using the Model-View-Controller(MVC) design pattern. 

The controller is also the entry point for an automated test using Jasmine.

Layers:
* **Controller** (actions are called from here):

***

     newTodo(title)
     itemEdit(item)
     itemEditDone(item)
     itemEditCancel(item)
     itemRemove(item)
     itemToggle(item)
     removeCompleted()
     toggleAll(status)
     showAll
     showActive
     showCompleted
     updateCount
     filter
     updateFilterState
***

* **Views**: 
Renders and filters the different views, like all, 'active', 'completed’.
* **Model**. 
Create, Read, Update, Remove, removeAll and Counts are used to manage data in the storage.
* Data is stored using the session **Storage**.
* **Helpers**. 
Helper methods are used to query selector and encapsulate the DOM

# Bugs



***
controller.js line 95

`Controller.prototype.adddItem = function (title)`

***

***
store.js line 84

  `var newId = "";`
  `var newId = Date.now();`

***




***
index.html line 16

`<input class="toggle-all" id="toggle-all" type="checkbox">`

***


Resources:

* [Journey Through The JavaScript MVC Jungle](https://www.smashingmagazine.com/2012/07/journey-through-the-javascript-mvc-jungle/)
* [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book/#detailmvcmvp)
* [Digesting JavaScript MVC - Pattern Abuse Or Evolution?](https://addyosmani.com/blog/digesting-javascript-mvc-pattern-abuse-or-evolution/)