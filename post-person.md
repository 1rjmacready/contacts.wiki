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