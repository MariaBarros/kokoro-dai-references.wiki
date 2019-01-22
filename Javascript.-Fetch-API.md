The Fetch API provides an interface for fetching resources (including across the network). It will seem familiar to anyone who has used XMLHttpRequest, but the new API provides a more powerful and flexible feature set.

Fetch provides a generic definition of ``Request`` and ``Response`` objects (and other things involved with network requests). This will allow them to be used wherever they are needed in the future, whether it’s for service workers, Cache API and other similar things that handle or modify requests and responses, or any kind of use case that might require you to generate your own responses programmatically.

It also provides a definition for related concepts such as **CORS** and the **HTTP origin header semantics**, supplanting their separate definitions elsewhere.

The ``fetch()`` method takes one mandatory argument, the path to the resource you want to fetch. It returns a ``Promise``  that resolves to the ``Response`` to that request, whether it is successful or not. You can also optionally pass in an init options object as the second argument.

Once a ``Response`` is retrieved, there are a number of methods available to define what the body content is and how it should be handled.

See more [here](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API).

***
The **Fetch API** provides a JavaScript interface for accessing and manipulating parts of the HTTP pipeline, such as requests and responses. It also provides a global ``fetch()`` method that provides an easy, logical way to fetch resources asynchronously across the network.

This kind of functionality was previously achieved using XMLHttpRequest. Fetch provides a better alternative that can be easily used by other technologies such as [Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API). 

The fetch specification differs from ``jQuery.ajax()`` in two main ways:
* The Promise returned from fetch() **won’t reject on HTTP error status** even if the response is an HTTP 404 or 500. Instead, it will resolve normally (with ok status set to false), and it will only reject on network failure or if anything prevented the request from completing.
* By default, fetch **won't send or receive any cookies from the server**, resulting in unauthenticated requests if the site relies on maintaining a user session (to send cookies, the credentials init option must be set).

A basic fetch request is really simple to set up. Have a look at the following code:
```
fetch('http://example.com/movies.json')
  .then(function(response) {
  	// Extract the JSON body content from the response
  	// We use the json() method (defined on the Body mixin, 
  	// which is implemented by both the Request and Response objects.
    return response.json();
  })
  .then(function(myJson) {
    console.log(JSON.stringify(myJson));
});
```

Fetch requests are controlled by the connect-src directive of [Content Security Policy](https://developer.mozilla.org/en-US/docs/Security/CSP/CSP_policy_directives) rather than the directive of the resources it's retrieving.

The ``fetch()`` method can optionally accept a second parameter, an ``init`` object that allows you to control a number of different settings:

See [fetch()](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch) for the full options available, and more details.

Example: POST method implementation
```
postData(`http://example.com/answer`, {answer: 42})
  .then(data => console.log(JSON.stringify(data))) // JSON-string from `response.json()` call
  .catch(error => console.error(error));

function postData(url = ``, data = {}) {
  // Default options are marked with *
    return fetch(url, {
        method: "POST", // *GET, POST, PUT, DELETE, etc.
        mode: "cors", // no-cors, cors, *same-origin
        cache: "no-cache", // *default, no-cache, reload, force-cache, only-if-cached
        credentials: "same-origin", // include, *same-origin, omit
        headers: {
            "Content-Type": "application/json",
            // "Content-Type": "application/x-www-form-urlencoded",
        },
        redirect: "follow", // manual, *follow, error
        referrer: "no-referrer", // no-referrer, *client
        body: JSON.stringify(data), // body data type must match "Content-Type" header
    })
    .then(response => response.json()); // parses response to JSON
}
```
**Sending a request with credentials included**
To cause browsers to send a request with credentials included, even for a cross-origin call, add ``credentials: 'include'`` to the ``init`` object you pass to the ``fetch()`` method.

```
fetch('https://example.com', {
  credentials: 'include'  
})
```
If you only want to send credentials if the request URL is on the same origin as the calling script, add ``credentials: 'same-origin'``.
```
// The calling script is on the origin 'https://example.com'
fetch('https://example.com', {
  credentials: 'same-origin'  
})
```
To instead ensure browsers don’t include credentials in the request, use ``credentials: 'omit'``.
```
fetch('https://example.com', {
  credentials: 'omit'  
})
```