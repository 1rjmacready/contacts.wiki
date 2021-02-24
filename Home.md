This is an exercise in learning. How can you learn a new technology and benefit from those learnings months or years from now? Years might be a stretch (especially with front-end technologies), but I can say that the practices I will be showing you have been very helpful to me. 

I'll be building a spring boot app and documenting it so I can remember what I did. When I am learning something new (online course, certification study, etc...), I like to create a private repo in GitHub. Here is a sample for learning a little Spring Boot.

* Go to the [Spring Initializer](https://start.spring.io/) and select the following fields

![](https://github.com/1rjmacready/contacts/blob/main/images/Screen_Shot_2021-02-22_at_6.53.03_AM.jpg)

Note: the mark-up for the image above was generated with the following script (it is good to know a bit of scripting):
```
#!/bin/bash
# replaces spaces with underscores from the file names in the current directory
for f in *\ *; do mv "$f" "${f// /_}"; done

for f in `ls Screen*`; do
  echo "![](https://github.com/1rjmacready/contacts/blob/main/images/$f)"
done
```

I have a Mac, this really comes in handy when you are studying for a certification. I might be watching a course on AWS, maybe something to study for a certification and I'll keep hitting [CMD-SHIFT-4] and generating a bunch of screen shots (on Mac, default name for screen shots start with `Screen Shot`). I run the script above after I go through a section, I upload the images and then just paste the generated markdown for all the images and paste them in a wiki page and I can study on the train ride into town. If you are doing screenshots from acloudguru, pluralsite, etc.., this repository must be private since those images are not yours to share with others.

Let's keep going lets add a dependency to [lombok](https://projectlombok.org/) to [build.gradle](https://github.com/1rjmacready/contacts/commit/685b3ac2cadc7d584f345caf27878a915e714214). This library allows us to avoid a bit of code (constructors, getters, setters, etc...) with the use of annotations. Whoops! forgot to add the [annotation processor](https://github.com/1rjmacready/contacts/commit/b11a4b03a059c9010ea71cbc4934d35139dbe79f)

* Create a populated 'Contacts' [table, repository, and model](https://github.com/1rjmacready/contacts/commit/54e7a36d5ff51e6a3f366b801121c2bc9ca51165)
* Now you have not created any REST endpoints but you can start up the application and access your [in-memory database](http://localhost:8080/h2-console)
![](https://github.com/1rjmacready/contacts/blob/main/images/Screen_Shot_2021-02-22_at_6.53.00_PM.jpg)
* Create a [service interface](https://github.com/1rjmacready/contacts/commit/fb2281efbbec9e35495da3647cc805330aad7ad0) that will be used by a controller.
* Create a [test & controller](https://github.com/1rjmacready/contacts/commit/2979ac764ce835f815f8f614d4c814894877a7bd) 
  * Note: there is not a service implementation. With test driven development, you can start writing a test for a controller and say, we'll need a ContactService (which I would normally create when coding the controller) and it should have a `getAll` method that will return a `List<Contact>', we don't need to worry about how it gets the Contacts, we'll code that later. 
* When you check-in code, be sure to Analyze -> Inspect Code it so you can check in the highest quality code.
![](https://github.com/1rjmacready/contacts/blob/main/images/Screen_Shot_2021-02-23_at_7.05.27_PM.jpg)
* Test and implement the [DatabaseContactService](https://github.com/1rjmacready/contacts/commit/c3d9d56cf30ea4b31366a6e3c66bcccf14ce05b0)


