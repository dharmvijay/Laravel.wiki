'''Cross-origin resource sharing''' ('''CORS''') is a mechanism that allows restricted [[Web resource|resources]] on a [[web page]] to be requested from another [[domain name|domain]] outside the domain from which the first resource was served.<ref name="mozhacks_cors" /> A web page may freely embed cross-origin images, [[style sheet (web development)|stylesheets]], scripts, [[HTML element|iframes]], and videos.<ref>{{cite web|url=https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy#Cross-origin_network_access |title=Same-origin policy / Cross-origin network access|publisher=MDN}}</ref> Certain "cross-domain" requests, notably [[Ajax (programming)|Ajax]] requests, are forbidden by default by the [[same-origin policy|same-origin security policy]].

CORS defines a way in which a browser and server can interact to determine whether or not it is safe to allow the cross-origin request.<ref name="nczonline1">{{cite web|url=http://www.nczonline.net/blog/2010/05/25/cross-domain-ajax-with-cross-origin-resource-sharing/ |title=Cross-domain Ajax with Cross-Origin Resource Sharing |publisher=NCZOnline |date= |accessdate=2012-07-05}}</ref> It allows for more freedom and functionality than purely same-origin requests, but is more secure than simply allowing all cross-origin requests. The specification for CORS was originally published as a [[World Wide Web Consortium|W3C]] Recommendation<ref>{{cite web|url=http://www.w3.org/TR/cors/|title=Cross-Origin Resource Sharing|publisher=}}</ref> but that document is obsolete.<ref>{{cite web|url=https://www.w3.org/2017/08/16-webappsec-minutes.html#item03|title=WebAppSec Working Group Minutes|publisher=}}</ref> The current actively-maintained specification that defines CORS is [[WHATWG]]'s Fetch Living Standard.<ref>{{cite web|url=https://fetch.spec.whatwg.org/|title=Fetch Living Standard|publisher=}}</ref>

== How CORS works ==
The CORS standard describes new HTTP headers which provide browsers a way to request remote URLs only when they have permission.  Although some validation and authorization can be performed by the server, it is generally the browser's responsibility to support these headers and honor the restrictions they impose.

For Ajax and [[Request method|HTTP request methods]] that can modify data (usually HTTP methods other than GET, or for POST usage with certain MIME types), the specification mandates that browsers "preflight" the request, soliciting supported methods from the server with an HTTP OPTIONS request method, and then, upon "approval" from the server, sending the actual request with the actual HTTP request method. Servers can also notify clients whether "credentials" (including Cookies and HTTP Authentication data) should be sent with requests.<ref>{{cite web|url=https://hacks.mozilla.org/2009/07/cross-site-xmlhttprequest-with-cors/ |title=cross-site xmlhttprequest with CORS |publisher=MOZILLA |date= |accessdate=2012-09-05}}</ref>

[[File:Flowchart_showing_Simple_and_Preflight_XHR.svg]]

== Simple example ==

Suppose a user visits <nowiki>http://www.example.com</nowiki> and the page attempts a cross-origin request to fetch the user's data from <nowiki>http://service.example.com</nowiki>.  A CORS-compatible browser will attempt to make a cross-origin request to <nowiki>service.example.com</nowiki> as follows.

# The browser sends the OPTIONS request with an <code>Origin</code> [[HTTP header]] to <nowiki>service.example.com</nowiki> containing the domain that served the parent page:<pre><nowiki>Origin: http://www.example.com</nowiki></pre>
# The server at service.example.com may respond with:
#* An <code>Access-Control-Allow-Origin</code> (ACAO) header in its response indicating which origin sites are allowed. For example: <pre><nowiki>Access-Control-Allow-Origin: http://www.example.com</nowiki></pre>Since www.example.com matches the parent page, the browser then performs the cross-origin request.
#* An <code>Access-Control-Allow-Origin</code> (ACAO) header with a wildcard that allows all domains: <pre>Access-Control-Allow-Origin: *</pre>
#* An error page if the server does not allow a cross-origin request

A wildcard same-origin policy is appropriate when a page or API response is considered completely public content and it is intended to be accessible to everyone, including any code on any site. For example, a freely-available [[web font]] on a public hosting service like [[Google Fonts]].

A wildcard same-origin policy is also widely and appropriately used in the [[object-capability model]], where pages have unguessable URLs and are meant to be accessible to anyone who knows the secret.

The value of "*" is special in that it does not allow requests to supply credentials, meaning it does not allow HTTP authentication, client-side SSL certificates, or cookies to be sent in the cross-domain request.<ref>[http://www.w3.org/TR/cors/#resource-requests Cross-Origin Resource Sharing]. W3.org. Retrieved on 2014-04-12.</ref>

Note that in the CORS architecture, the ACAO header is being set by the external web service (''service.example.com''), not the original web application server (''www.example.com''). Here, ''service.example.com'' uses CORS to permit the browser to authorize ''www.example.com'' to make requests to ''service.example.com''.

== Preflight example ==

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

== Headers ==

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