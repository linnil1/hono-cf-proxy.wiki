To rewrite both the request and response, you can utilize a combination of the methods described above [1](https://github.com/linnil1/hono-cf-proxy/wiki/Rewrite-response-(%60-rewrite_res%60)) [2](https://github.com/linnil1/hono-cf-proxy/wiki/Rewrite-resquest-(%60-rewrite_req%60)).
Alternatively, you can save all the data in the mutable way by Hono variables:
access via `c.get()` and write via `c.set()`.
The values can be in either JSON or string format, depending on the type.
This approach simplifies modification compared the overwriting with a new object one.

Two middlewares are involved:

1. `handleReqResVar`: This middleware extracts information from the request object (method, headers, queries, body) and creates a response object from variables (status, header, body).
2. `variableProxy`: This middleware uses variables to fetch data and extracts the response object to variables (status, header, body).

![image](https://github.com/linnil1/hono-cf-proxy/assets/14067508/518f32f8-e60c-4859-a432-26761a08a218)

```javascript
app.use("/rewrite_req_res/*", handleReqResVar());

// Middleware to modify request and response variables you desired
app.use("/rewrite_req_res/*", async (c, next) => {
    // Modify request query parameters
    let queries = c.get("queries");
    queries["query"] = "add_query_value";
    c.set("queries", queries);

    await next(); // Proceed to next middleware

    // Modify response body
    const body = c.get("resp_body")
    body["add_resp"] = true
    c.set("resp_body", body)
    c.set("status", 201)
});
app.all("/rewrite_req_res/*", variableProxy("http://httpbin.org/anything"))
```

The details of extracting/combining variables into objects are not described here;
Go to [code](https://github.com/linnil1/hono-cf-proxy/blob/main/src/utils_basic.ts#L48C54-L48C55) for more detail

```bash
$ curl http://localhost:8787/rewrite_req_res/get -i
HTTP/1.1 201 Created
Content-Length: 215
Date: Sun, 25 Feb 2024 15:22:19 GMT
Content-Type: application/json
Server: uvicorn

{
  "method": "GET",
  "client": [
    "127.0.0.1",
    40390
  ],
  "path": "get",
  "headers": {
    "host": "localhost:5000",
    "accept": "*/*",
    "user-agent": "curl/7.81.0"
  },
  "query_params": {
    "query": "add_query_value"
  },
  "body": "",
  "json": {},
  "add_resp": true
}