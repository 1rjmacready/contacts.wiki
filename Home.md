This is an exercise in learning. How can you learn a new technology and benefit from those learnings months or years from now? Years might be a stretch (especially with front-end technologies), but I can say that the practices I will be showing you have been very helpful to me. 

I'll be building a spring boot app and documenting it so I can remember what I did. When I am learning something new (online course, certification study, etc...), I like to create a private repo in GitHub. 

#### My computer set-up

* Mac OS Catalina
* java version "1.8.0_171" (required for some client work)
* IntelliJ IDEA 2020.3.2 (Ultimate Edition)
  * For gradle preferences
    * Build and run using IntelliJ IDEA
    * Run tests using Intellij IDEA

#### Here is a sample for learning a little Spring Boot.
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
  * Refactored [ExceptionHandler](https://github.com/1rjmacready/contacts/commit/7be5d2d4b4f22bf132366bf57382b792e89505b8) and ExceptionReponse.
* Added get and delete [endpoints](https://github.com/1rjmacready/contacts/commit/48e9e3cbd0e64d6e525f83b16bf6257b19a2106c) and did a bit of clean-up.

#### Testing Notes
The unit tests located in `src/test/java` are meant to run fast. We have one test that is more like an integration test. The ContactsApplicationTests is a test that makes sure everything is wired up properly and starts up the database. An integration test officially tests the application as it goes against actual dependent services, such as the database in our example. We are going to be adding some tests that hit our controller's endpoints. 
* Let's create a new test folder for [integration tests](https://github.com/1rjmacready/contacts/commit/367ae4707fd6884ec7ba9111be1c2d959cc7c881) and move the ContactsApplicationTests there. Also, note the updated annotations for JUnit5. 
* Add the [rest-assured](https://github.com/rest-assured/rest-assured/wiki/GettingStarted) libraries to the project and write an integration test for the [GET /contacts](https://github.com/1rjmacready/contacts/commit/c4c7cb2ff0d58655e3b837b27df538be25cd4e46) endpoint. 
* Add [tests](https://github.com/1rjmacready/contacts/commit/a037d467ca647893e119c975eae4a377183ab74c) for `GET /contacts/1`, 'POST /contacts' and `DELETE /contacts/5'. I added the `@Order` annotations so the test would run in order. The database is just spinning up once for this test and I want the 'getContacts' test to run when four records exist in the database. 

##### [Wiremock](http://wiremock.org/)
What if you make a rest call to a third party api? How can we make an integration test for this situation?
* First let's create a [simple controller](https://github.com/1rjmacready/contacts/commit/7e8bd9e4e1431ae5047f9641865daebcaf694fd8) that makes a rest call to a [dummy api](http://dummy.restapiexample.com/)
* The controller makes a call to `http://dummy.restapiexample.com/api/v1/employees` and the response is returned from the `employees` endpoint of our new controller. Note: this is a contrived example for a demonstrate wiremock.
* Now lets record the call to `http://localhost:8080/api/v1/employees` by first downloading the standalone jar from wiremock.
* Start-up the wiremock server: `java -jar  wiremock-standalone-2.27.2.jar --record-mappings --proxy-all="http://dummy.restapiexample.com"
`
* By default, the wirmock server is running on port 8080 so when we hit `http://localhost:8080/api/v1/employees` the request is proxied to `http://dummy.restapiexample.com/api/v1/employees' and two new directories were generated.
  * mappings: when you call `/api/v1/employees` return the content referenced in the specified file in the `__files` directory
  * __files: contains the content of the recorded requests.
* Copy `__files` directory and [contents](https://github.com/1rjmacready/contacts/commit/24f658cd380df9442586f2289385460a2567f2e0) to the integration test `resources` folder. With JUnit4 I would have copied the `mapping` folder also but it appears that functionality is not working as it was before.
* Added wiremock dependency and created test for the `/wageearners` [endpoint](https://github.com/1rjmacready/contacts/commit/12203ba0ddb40499355cfc782ed7c3c21769f45a).

  

#### Health
Programming by nature is a very inactive vocation. Take steps to get healthy and stay healthy. Here is a great [book](https://www.amazon.com/New-Fit-Fat-Covert-Bailey/dp/0395585643/ref=pd_lpo_14_img_1/139-5712436-8351666?_encoding=UTF8&pd_rd_i=0395585643&pd_rd_r=fff01c5b-838b-4662-83cc-cf85612ad60f&pd_rd_w=qQGwz&pd_rd_wg=KD5fw&pf_rd_p=16b28406-aa34-451d-8a2e-b3930ada000c&pf_rd_r=EBHW3JPF3704EBN984YC&psc=1&refRID=EBHW3JPF3704EBN984YC). The premise is using heart rate to gauge exercise effort. This book is ancient but still relevant. 

When you feel that you get to a point that feels healthy to you, establish a set point for yourself so when it is exceeded, you know you need to take action. 

Example: In general the more a person weighs, the fewer pull-ups that person can do. For me, if I cannot do a certain amount of pull-ups, I know I need to do more aerobic exercise and/or lower the [candy and chips]/[real food] ratio. 

Good aerobic exercises:
* Walking and/or Running
* Jumping Rope (perhaps jump for a minute, walk for five min, repeat)

Good Strength exercises:
* Push-ups
* Pull-ups

Keep a good sense of balance. Use a slant board, positioning a single foot pointing up, left, and right. Maintaining your balance in these positions is really good for strengthing your core. 

Possible ways to minimize carpal tunnel syndrome
* Switch mouse hands
* Do the strenth exercises noted above; if you can't do a pull-up, just hang on the bar as long as you can


