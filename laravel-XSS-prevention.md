
* instead of using {{}} The {{{ }}} escape the string.
this clear output, what about saving data in database, clearing sql injection codes, javascript code from form feilds
XSS is solved by escaping the output ( {{{ $var }}} ), so the html/js doesn't get executed.
* Create a middeleware to filter out tags from request.

```PHP


namespace App\Http\Middleware;
use Closure;
use Illuminate\Http\Request;
class XSSMiddleware
{
    public function handle(Request $request, Closure $next)
    {
        $input = $request->all();
        array_walk_recursive($input, function(&$input) {
            $input = strip_tags($input);
        });
        $request->merge($input);
        return $next($request);
    }
}

```

* Laravel query builder uses PDO paramater binding, you don't have to worry about SQL injection. Of course If you use raw queries, you have to deal with them by yourself.

// You are safe
$results = DB::select("select * from users where id = ?", array(Input::get('id')));

// You are NOT safe
$results = DB::select(DB::raw("select * from users where id =".Input::get('id')));
XSS is more complex than SQL injection. You need a third party library. I suggest HTML Purifier

* Add security headers
```PHP
<?php

namespace App\Http\Middleware;

use Closure;

class SecureHeaders
{
    // Enumerate headers which you do not want in your application's responses.
    // Great starting point would be to go check out @Scott_Helme's:
    // https://securityheaders.com/
    private $unwantedHeaderList = [
        'X-Powered-By',
        'server',
    ];
    public function handle($request, Closure $next)
    {
        $this->removeUnwantedHeaders($this->unwantedHeaderList);
        $response = $next($request);
        $response->headers->set('Referrer-Policy', 'no-referrer-when-downgrade');
        $response->headers->set('X-Content-Type-Options', 'nosniff');
        $response->headers->set('X-XSS-Protection', '1; mode=block');
        $response->headers->set('X-Frame-Options', 'DENY');
        $response->headers->set('Feature-Policy', "vibrate 'self'");
        $response->headers->set('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
        $response->headers->set('Content-Security-Policy', "style-src 'unsafe-inline' 'self' https://fonts.googleapis.com"); // Clearly, you will more elaborate here.
        return $response;
    }
    private function removeUnwantedHeaders($headerList)
    {
        foreach ($headerList as $header)
            header_remove($header);
    }
}


```