
The entrypoint `/basic` forwards requests to the target. In the demonstration, `httpbin.org` serves as the target.

``` javascript
import { Hono } from "hono";
import type { Context, Handler } from "hono";

const app = new Hono();

// Proxy the request to target URL
function basicProxy(target_url: string = ""): Handler {
  return async (c: Context) => {
    let path = target_url ? target_url + c.req.path : c.req.url;
    if (c.req.query()) path = path + "?" + new URLSearchParams(c.req.query());
    const rep = await fetch(path, {
      method: c.req.method,
      headers: c.req.raw.headers,
      body: c.req.raw.body,
    });
    return rep
  };
}
app.all("/basic/*", basicProxy("http://httpbin.org/anything"));
```

``` json
$ curl localhost:8787/basic/get
{
  "args": {}, 
  "data": "", 
  "files": {}, 
  "form": {}, 
  "headers": {
    "Accept": "*/*", 
    "Host": "httpbin.org", 
    "User-Agent": "curl/7.81.0", 
  }, 
  "json": null, 
  "method": "GET", 
  "origin": "127.0.0.1", 
  "url": "https://httpbin.org/anything/basic/get"
}
