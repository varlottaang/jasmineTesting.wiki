# Intro
**MVC separates the concerns in an application down into three parts:**

* **Models** represent the domain-specific knowledge and data in an application. Think of this as being a ‘type’ of data you can model, like a User, Photo or Note. Models should notify anyone observing them about their current state (e.g Views).
* **Views** are typically considered the User-interface in an application (e.g your markup and templates), but don’t have to be. They should know about the existence of Models in order to observe them, but don’t directly communicate with them.
* **Controllers** handle the input (e.g clicks, user actions) in an application and Views can be considered as handling the output. When a Controller updates the state of a model (such as editing the caption on a Photo), it doesn’t directly tell the View. This is what the observing nature of the View and Model relationship is for.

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