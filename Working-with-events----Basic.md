Events represent any event that take place in the DOM and  can be user-generated or by an API. Each event contains properties and methods.

The most common way to respond to an event is by addEventListener.

### Event Listener for a button in the DOM
`//Getting the button by element id`Getting the button by element id

  const clickableButton = document.getElementById("button1");
  if (clickableButton){
	// Use the same function for responding to click and focus events
	clickableButton.addEventListener("click", btnEventListener);
	clickableButton.addEventListener("focus", btnEventListener);

	function btnEventListener(e){
		console.log(e.type);
	}
}