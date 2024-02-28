In this example, the middleware is utilized to modify the response after the main processing block (`await next();`).
Since the Response object is immutable,
the data is extracted, modified, and then a new Response object is created to overwrite the original one.
`
```javascript
// Middleware to modify response data and headers
app.use("/rewrite_res/*", async (c, next) => {
    await next(); // Wait for next middleware
    // Parse response body as JSON
    const data = JSON.parse(await c.res.text());
    // Add response headers to data
    data["response_headers"] = Object.fromEntries(c.res.headers);
    // Create new response with modified data
    c.res = new Response(JSON.stringify(data), {
        status: 400, // Set status code to 400
        headers: c.res.headers // Use original headers
    });
    // Remove "Server" header and add custom header
    c.header("Server", ""); // Remove "Server" header
    c.header("in_after_rep", "add_in_after_rep_value"); // Add custom header
});
app.all("/rewrite_res/*", basicProxy("http://httpbin.org/anything"))
```

Output
``` bash
$ curl http://localhost:8787/rewrite_res/get -i
HTTP/1.1 400 Bad Request
Content-Length: 522
Date: Thu, 01 Feb 2024 14:18:45 GMT
Content-Type: application/json
Access-Control-Allow-Origin: *
access-control-allow-credentials: true
in_after_rep: add_in_after_rep_value

{
  args: {},
  data: '',
  files: {},
  form: {},
  headers: { Accept: '*/*', Host: 'httpbin.org', 'User-Agent': 'curl/7.81.0' },
  json: null,
  method: 'GET',
  url: 'https://httpbin.org/anything/rewrite_res/get',
  response_headers: {
    'access-control-allow-credentials': 'true',
    'access-control-allow-origin': '*',
    connection: 'keep-alive',
    'content-length': '352',
    'content-type': 'application/json',
    date: 'Thu, 01 Feb 2024 14:18:45 GMT',
    server: 'gunicorn/19.9.0'
  }
}
