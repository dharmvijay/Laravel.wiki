

# == Preflight example ==

When performing certain types of cross-domain Ajax requests, modern browsers that support CORS will insert an extra "preflight" request to determine whether they have permission to perform the action.

<pre>
OPTIONS /
Host: service.example.com
Origin: http://www.example.com
</pre>

If service.example.com is willing to accept the action, it may respond with the following headers:

<pre>
Access-Control-Allow-Origin: http://www.example.com
Access-Control-Allow-Methods: PUT, DELETE
</pre>

# == Headers ==

The HTTP headers that relate to CORS are

=== Request headers ===

* Origin
* Access-Control-Request-Method
* Access-Control-Request-Headers

=== Response headers ===

* Access-Control-Allow-Origin
* Access-Control-Allow-Credentials
* Access-Control-Expose-Headers
* Access-Control-Max-Age
* Access-Control-Allow-Methods
* Access-Control-Allow-Headers