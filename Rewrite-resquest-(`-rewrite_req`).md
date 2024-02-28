This example demonstrates how to modify the request object
by extracting data from the original request
and then creating a new `Request` object to overwrite it.
This is necessary because the `Request` object is also immutable.


```javascript
// Middleware to modify the request (header, method, query, data)
app.use("/rewrite_req/*", async (c, next) => {
    // Extract URL information
    let urlObj = new URL(c.req.url);
    let path = "/post"; // Rewrite path
    let queries = c.req.query();
    queries["add_query"] = "add_query_value"; // Add query parameter

    // Modify headers
    let headers = Object.fromEntries(c.req.raw.headers);
    headers["add_header"] = "add_header_value"; // Add custom header

    // Prepare data for the request body
    let data = {"data": "data1"};

    // Create a new Request object with modified properties
    const req = new Request(
        urlObj.origin + path + "?" + new URLSearchParams(queries),
        {
            method: "POST", // Override request method to POST
            headers: headers,
            body: JSON.stringify(data),
        }
    );

    // Update the request object with the new request
    c.req.raw = req
    c.req.path = path
    await next(); // Proceed to the next middleware
});

// Proxy modified requests to httpbin.org
app.use("/rewrite_req/*", basicProxy("http://httpbin.org/anything"));
```



```javascript
$ curl "localhost:8787/rewrite_req?a=b"
{
  "args": {
    "a": "b",
    "add_query": "add_query_value"
  },
  "data": "{\"data\":\"data1\"}",
  "files": {},
  "form": {},
  "headers": {
    "Accept": "*/*",
    "Add-Header": "add_header_value",
    "Content-Length": "16",
    "Content-Type": "text/plain;charset=UTF-8",
    "Host": "httpbin.org",
    "User-Agent": "curl/7.81.0",
  },
  "json": {
    "data": "data1"
  },
  "url": "https://httpbin.org/post?a=b&add_query=add_query_value"
}
