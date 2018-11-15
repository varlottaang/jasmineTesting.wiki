

# Intro

TodoMVC is a project which offers the same Todo application implemented using MV* concepts in most of the popular JavaScript MV* frameworks of today.

**MVC separates the concerns in an application down into three parts:**

* **Models** represent the domain-specific knowledge and data in an application. Think of this as being a ‘type’ of data you can model, like a User, Photo or Note. Models should notify anyone observing them about their current state (e.g Views).
* **Views** are typically considered the User-interface in an application (e.g your markup and templates), but don’t have to be. They should know about the existence of Models in order to observe them, but don’t directly communicate with them.
* **Controllers** handle the input (e.g clicks, user actions) in an application and Views can be considered as handling the output. When a Controller updates the state of a model (such as editing the caption on a Photo), it doesn’t directly tell the View. This is what the observing nature of the View and Model relationship is for.

**Documentation**

* [Home](https://github.com/varlottaang/jasmineTesting/wiki)
* [TodoList App](https://github.com/varlottaang/jasmineTesting/wiki/to-do-list-app)
* [Bug Fixing](https://github.com/varlottaang/jasmineTesting/wiki/Bug-fixing)
* [Audit](https://github.com/varlottaang/jasmineTesting/wiki/Audit)

**External Resources:**
* [http://todomvc.com/](http://todomvc.com/)