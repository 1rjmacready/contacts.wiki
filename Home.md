This is an exercise in learning. How can you learn a new technology and benefit from those learnings months or years from now? Years might be a stretch (especially with front-end technologies), but I can say that the practices I will be showing you have been very helpful to me. 

I'll be building a spring boot app and documenting it so I can remember what I did. When I am learning something new (online course, certification study, etc...), I like to create a private repo in GitHub. Here is a sample for learning a little Spring Boot.

* Let's create the [app](create-app)
* Modify the app and start [coding](start-coding)
* Download [Postman](https://www.postman.com/downloads/) and lets hit the [/persons](get-person) endpoint
* Build a POST request to [/persons](post-person) endpoint
* Validate user input
  * Update build.gradle and add and test the [Contact model](https://github.com/1rjmacready/contacts/commit/4a041d020cfa0bbaedccf13e1efcc51335ba4d4c)
    * The regular expressions are not the best, just examples. Master [Regular Expressions](https://www.amazon.com/Mastering-Regular-Expressions-Jeffrey-Friedl/dp/0596528124/ref=sr_1_1?dchild=1&keywords=regular+expressions&qid=1614309084&sr=8-1) and you will be a hero in whatever language you are coding. 
  * Update the POST method with the [@Valid](https://github.com/1rjmacready/contacts/commit/3cd49991712295f8c6f52badcf923bd85c04af01) annotation so the Contact will be validated.
  * Check it out in [Postman](post-validation)
  * The response from Postman was terrible, lets build an [ExceptionHandler](https://github.com/1rjmacready/contacts/commit/54233c90463b3e8ee7f687a3cf9caee5166bd24d) and see how it look [now](post-validation-improved)
* Added get and delete [endpoints](https://github.com/1rjmacready/contacts/commit/48e9e3cbd0e64d6e525f83b16bf6257b19a2106c) and did a bit of clean-up.


