# Creating & Modifying Attacks
We recommend creating attacks with the admin web app's Attack Builder:  
![screenshot](https://user-images.githubusercontent.com/9021719/39608658-dd9ac762-4ef7-11e8-9667-9f255fba52f6.jpg)

But if you are familiar with the architecture of whoof attacks you could assemble your own JSON file in the appropriate structure and [import](https://github.com/compewter/whoof/wiki/Importing-&-Exporting-Attacks) it.

## Attack Builder Sections
For this wiki we will walk through how to build the example attack _log_.

### Describe
In this section you provide a _unique_ **name** for the attack. The name must not already be used by an attack in your database. You can [delete](https://github.com/compewter/whoof/wiki/) or rename another attack if you have a name conflict.  
Additionally you should provide a brief **description** of the attack which is visible in the list of attacks in the attacks section.
![ss](https://user-images.githubusercontent.com/9021719/42058477-5eb6478c-7ad5-11e8-983e-8f8ce926c8d6.jpg)

### Inputs
The inputs section is where you add any necessary inputs for the admin to set before executing an attack. In our log example, we need to provide an input for the message to pass to console.log in the target's page:  
![ss](https://user-images.githubusercontent.com/9021719/42058714-219f9942-7ad6-11e8-97e8-e0369625089d.jpg)

Inputs can be added with the add button (highlighted in green), and removed with the remove button(highlighted in red):  
![ss](https://user-images.githubusercontent.com/9021719/42058911-b3f6b820-7ad6-11e8-8aef-07d028d2687b.jpg)

Input Parameters:  
**Name**: This is the name of the input as shown in the attack module.  
**Description**: This is the description of the input as shown in the attack module.  
**HTML Type**: This sets the type parameter of the HTML input element so that it can do basic input validation (e.g. _email_ would attempt to validate the input as a valid email). Common values: _text_, _url_, _email_, _date_, see [input types](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Form_%3Cinput%3E_types).  
**Default Value**: This is the value used if an input isn't provided.

### Prepare Function
This function is executed in the admin's web app before sending the attack instructions to the victim for execution. It's purpose is to programmatically prepare the execute function. It's two parameters are **params** and **logger**.  
**logger** is a function which is used to log something in the admin terminal (e.g. logger('attack successfully prepared')).  
**params** is a JavaScript object which contains all of the input names and values set by the admin before execution. For example, with our _log_ attack, the input _message_ would be available to read and edit as _params.message_. Additionally you can add any other parameters you would like to have accessible in the execute function (e.g. params.anotherValue = 'something useful'). The prepare function must return **params**.  

You can prevent an attack from being executed for any reason by setting _params.\_cancel\_attack_ to a [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) value in the prepare function.

![ss](https://user-images.githubusercontent.com/9021719/42060038-54974c6a-7ada-11e8-92b6-8194ee51a942.jpg)

### Execute Function
This is the function which is executed in the target page. It has one parameter **params**.  
**params** is the same _params_ object which was modified in the prepare function with additional parameters _victim_, and _\_attack\_instance\_id_.  
_params.victim_ is the ID visible in the victims section of the admin app.  
_params.\_attack\_instance\_id_ is a combination of the WebSocket ID and the current date time.  
These parameters are used to match the response from the target page with the appropriate victim and should not be modified carelessly.  

This is where you execute whatever functionality you would like in the target page. You access inputs set by the admin before execution as _params.inputName_. For example in our _log_ attack. This is where we would call console.log(params.message).

In addition to all other global variables in the target's page, there is the variable _socket_ which is the socket.io [socket](https://socket.io/docs/client-api/) used to communicate with whoof. Currently there are two events which you can emit, _message_ and _result_.

If you would like to log something in the admin terminal emit the event _message_ with the string you would like to log as such:
```
socket.emit('message', "Message to log")
```

When you are done executing your commands you can notify the admins with the results by emitting the event _result_ with an optional _message_ parameter which is logged in the admin terminal as such:
```
socket.emit('result', {
  message: `Successfully logged ${params.message}`,
  params
})
```
![ss](https://user-images.githubusercontent.com/9021719/42061842-5b1843a4-7ae0-11e8-98d1-3858ac5080fe.jpg)

### Followup Function
This function is executed in the admin web app after the _result_ event is received from the target. It has two parameters, **params** and **logger**.  
**params** is the params object emitted by the target page socket via the result event.  
**logger** is a function which is used to log something in the admin terminal (e.g. logger('result received from attack')).  
This function can be used to process any data received as a result of the attack and to notify admins.  
![ss](https://user-images.githubusercontent.com/9021719/42061988-eb8827e2-7ae0-11e8-9b40-c56fe51107ce.jpg)

### Saving
You can save your changes or new attack by clicking the save button:  
![ss](https://user-images.githubusercontent.com/9021719/42062116-63aedd10-7ae1-11e8-95c1-ab2eaffad50f.jpg)

### Executing
You can test your attack while developing by executing it with the execute button:  
![ss](https://user-images.githubusercontent.com/9021719/42062145-832a7906-7ae1-11e8-9fbd-0902f1bd5bd4.jpg)

### Deleting
If you are editing an existing attack you can delete it by clicking the delete button:  
![ss](https://user-images.githubusercontent.com/9021719/42062195-a88cd464-7ae1-11e8-84bf-aefbf2a2bdb5.jpg)
