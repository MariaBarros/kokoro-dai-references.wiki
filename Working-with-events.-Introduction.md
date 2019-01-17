Events represent any event that take place in the DOM. Each event contains properties and methods.

We are going to use the most common way to respond to an event: the addEventListener method. addEventListener has two arguments: the event's type and a callback function.

### Example: Event Listener for a button in the DOM
```
//Getting the button by element id                          ` 
//Getting the button by element id                          ` 
const clickableButton = document.getElementById("button1");
  if (clickableButton){
	// Use the same function for responding to click and focus events
	clickableButton.addEventListener("click", btnEventListener);
	clickableButton.addEventListener("focus", btnEventListener);

	function btnEventListener(e){
		console.log(e.type);
		// You also can remove the event listener
		clickableButton.removeEventListener(e.type);
	}	
}

// Event listener for a form
// Getting a form by element id 
const myForm = document.getElementById("myForm");
if(myForm){
	myForm.addEventListener("submit", formEventListener)

	function formEventListener(e){
		e.preventDefault();
	}

}
```