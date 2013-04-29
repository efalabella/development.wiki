# Error handling in Javascript
This document explains the way that Host Tools Web Client project manages the excepctions in client side.

## Error model
In order to represent the error information, there is a javascript object called _ErrorMessage_ which has the next properties:
* Message
* Url
* Line number
* Browser
* IP 

This class is defined in _\AppCode\btr.error.js_ file. 

## What kind of errors does this strategy support?
There are different types of errors in Javascript. All of these possible errors should be modeled in the _ErrorMessage_ model.

### AJAX errors
This kind of error happends when a POST, GET or PUT call fails. The event _$(document).ajaxError_ was overwritten to catch all AJAX exceptions. This event receives the next parameters:
* Event
* Request
* Settings

The error message is built by the combination of the _request.status_ and _request.statusText_ properties.

### General Javascript errors
The event _window.onerror_ was overwritten in order to manage each particular error. This event receives three parameters: 
* Error message
* Url (javascript file)
* Line number

### Custom Javascript error handling
In a particular case that it would relevant an special error message, it is necessary to use _try / catch_ sentence, and call the log method. 
Here an example:

``` Javascript
try {
	// code
	...
} catch (error) {
	...
	var msgError = new ErrorMessage();
	msgError.message = error.description;
	msgError.url = url;
	msgError.lineNumber = lineNumber;
	
	app.error.log(msgError);
}
```
## Log 
The method _app.error.log_ shows an error meesage in the browser console. The log shows an object with all the information in order to track the error.

## Persistance 
The method _app.error.log_ sends the error information to a server endpoint. In server side, the error message data is received in a JSON format, it is converted to a business object and then it is persisted. (Now this is a dummy method, but it should be modified to persist the data) 

## Grouping client errors
It would be a good practice to group some errors and then log them, in order to improve the server overload. The current implementation logs each error individually in the same moment that it happens.