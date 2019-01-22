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
    return response.json();
  })
  .then(function(myJson) {
    console.log(JSON.stringify(myJson));
  });
```