Let's keep going lets add a dependency to [lombok](https://projectlombok.org/) to [build.gradle](https://github.com/1rjmacready/contacts/commit/685b3ac2cadc7d584f345caf27878a915e714214). This library allows us to avoid a bit of code (constructors, getters, setters, etc...) with the use of annotations. Whoops! forgot to add the [annotation processor](https://github.com/1rjmacready/contacts/commit/b11a4b03a059c9010ea71cbc4934d35139dbe79f)

* Create a populated 'Contacts' [table, repository, and model](https://github.com/1rjmacready/contacts/commit/54e7a36d5ff51e6a3f366b801121c2bc9ca51165)
* Now you have not created any REST endpoints but you can start up the application locally and access your [in-memory database](http://localhost:8080/h2-console)
![](https://github.com/1rjmacready/contacts/blob/main/images/Screen_Shot_2021-02-22_at_6.53.00_PM.jpg)
* Create a [service interface](https://github.com/1rjmacready/contacts/commit/fb2281efbbec9e35495da3647cc805330aad7ad0) that will be used by a controller.
* Create a [test & controller](https://github.com/1rjmacready/contacts/commit/2979ac764ce835f815f8f614d4c814894877a7bd) 
  * Note: there is not a service implementation. With test driven development, you can start writing a test for a controller and say, we'll need a ContactService (which I would normally create when coding the controller) and it should have a `getAll` method that will return a `List<Contact>', we don't need to worry about how it gets the Contacts, we'll code that later. 
* When you check-in code, be sure to Analyze -> Inspect Code and address the issues so you can check in the highest quality code.
![](https://github.com/1rjmacready/contacts/blob/main/images/Screen_Shot_2021-02-23_at_7.05.27_PM.jpg)
* Test and implement the [DatabaseContactService](https://github.com/1rjmacready/contacts/commit/c3d9d56cf30ea4b31366a6e3c66bcccf14ce05b0)

[Home](https://github.com/1rjmacready/contacts/wiki)