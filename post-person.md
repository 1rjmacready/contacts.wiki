#### Create the [POST](https://github.com/1rjmacready/contacts/commit/a1d3cc2e29c9b508a8eed1366dbcddc5301ce8a7) endpoint and associated testing. 

Then endpoint in the controller was done in a test first fashion. When the following line was written: 
```
when(contactService.save(contactToSave)).thenReturn(id);
```
the `save` method did not exist on the contactService. I hit alt-enter and created the method on the interface and made the implementation return a null;

Same with this line
```
ResponseEntity<Contact> result = controller.saveContact(contactToSave);
```
the `saveContact` method did not exist so I kept calm and pressed alt-enter.

Note that this endpoint will not work because we have not implemented the `save` method in the implementation. 

* Now implement the [save method](https://github.com/1rjmacready/contacts/commit/b51ef35fa77536d68e9c762af38851240901b7c4) and test
* After I add the appropriate [annotations](https://github.com/1rjmacready/contacts/commit/18b388e5f7cfffdf53330ef2f254e1899b90f0e1) to the controller, our POST method works in Postman.

Now, I'd like to talk about this line in the new test
```
when(repository.save(any(ContactRecord.class))).thenReturn(record);
```
It is important that when we call the `save(Contact)` method on the service that all the fields from the Contact should be transferred to the ContactRecord. We can take the Contact that is passed in to the `save` method and change values to anything we want and the test will still pass. Any time I see one of the `any` methods from the Mockito library, I see a developer that is not familiar with what is available in Mockito or one that is just trying to get the appropriate code coverage. If I can modify an object passed into a method and the test still passes, that test sucks.

Update the code so it uses an [ArgumentMatcher](https://github.com/1rjmacready/contacts/commit/5a579784d2fd655738caa4b68a58fb7af85f1e9a). When I analyzed the code, it reminded me I could convert the ArgumentMatcher to a lambda expression.

This updated test verifies all fields on the Contact are copied to the ContactRecord

[Home](https://github.com/1rjmacready/contacts/wiki)