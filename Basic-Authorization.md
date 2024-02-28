The Hono official already provided  hard-coded authorization middleware:

## Basic (`/auth_original`, `/auth_original_basic`)
```javascript
import { bearerAuth } from "hono/bearer-auth"
app.use("/auth_original/*", bearerAuth({ token: "token1" }))
app.all("/auth_original/*", basicProxy("http://httpbin.org/anything"))

import { basicAuth } from "hono/basic-auth"
app.use("/auth_original_basic/*", basicAuth({ username: "linnil1", password: "linnil1" }))
app.all("/auth_original_basic/*", basicProxy("http://httpbin.org/anything"))
```

Curl Usage
``` bash
$ curl http://localhost:8787/auth_original/get -H "Authorization: Bearer token1"
$ curl http://linnil1:linnil1@localhost:8787/auth_original_basic/get
```

## JWT (`/auth_jwt`)

To dynamically generate a token instead of using hard-coded passwords/tokens,
JSON Web Tokens (JWT) are utilized in this application.
The JWT middleware is officially provided.
User information can be securely saved within the JWT payload.
The `sign(data, key, "HS256")` function generates a random token,
encrypting the data within the payload.
Consequently, when a user accesses our server with the token, the token will be checked,
and the user in the payload can be used for access control.

``` javascript
app.get("/auth_jwt/init", async (c) => {
  // Create JWT payload
  const data = {
    "username": "linnil1",
    "user_id": "linnil1",
    "exp": Math.floor(Date.now()/1000) + 60 * 5, // Expires in 5 minutes
  };
  // Sign JWT with secret key and algorithm
  return c.json({"token": await sign(data, "it-is-very-secret", "HS256")});
});

// JWT middleware to verify and decode JWT
app.use("/auth_jwt/*", jwt({
  secret: 'it-is-very-secret', // Secret key used to sign JWT
}));

// Route to return user information from JWT payload
app.all("/auth_jwt/*", async (c) => {
  const data = c.get("jwtPayload");
  return c.json({"user": data});
});
```


``` bash
$ curl localhost:8787/auth_jwt/init
{"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Imxpbm5pbDEiLCJleHAiOjE3MDY0NDA1MTh9.hAwcoNZ-r385taeH_EWJxzZWvU_lFH6Leeyz4_2CzaA"}

$ curl localhost:8787/auth_jwt -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR
5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Imxpbm5pbDEiLCJleHAiOjE3MDY0NDA1MTh9.hAwcoNZ-r385taeH_EWJxzZWvU_lFH6Leeyz4_2CzaA"
{"user":{"username":"linnil1","exp":1706440518}}
```

