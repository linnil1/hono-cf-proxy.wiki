By rewriting both request and response, you can combine multiple APIs into a single request.

``` javascript
app.use("/fetch_another/*", handleReqResVar())
app.use("/fetch_another/*", async (c, next) => {
    c.set("path", c.get("path").replace("/fetch_another", ""))
    await next()
    const rep = await fetch(target_url + "/get?another_query=true")
    const data = c.get("resp_body")
    data["fetch_another"] = await rep.json()
    c.set("resp_body", data)
})
app.all("/fetch_another/*", variableProxy("http://httpbin.org/anything"))
```

Result
``` bash
$ curl localhost:8787/fetch_another/get
{
  "args": {},
  "headers": {
    "Accept": "*/*",
    "Host": "httpbin.org",
    "User-Agent": "curl/7.81.0",
  },
  "origin": "xxx",
  "url": "https://httpbin.org/get",
  "another_fetch": {
    "args": {
      "another_query": "true"
    },
    "headers": {
      "Host": "httpbin.org",
    },
    "origin": "xxx",
    "url": "https://httpbin.org/get?another_query=true"
  }
}