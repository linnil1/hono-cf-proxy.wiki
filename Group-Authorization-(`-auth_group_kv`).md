To implement group-based authorization,
you can add an additional column in your user data, such as 'groups',
which contains an array of group names the user belongs to. Here's an example:

``` json
{
	"user_name": "linnil1",
	"groups": ["group1", "group2"],
}
```

With this setup, you can create a middleware function, `groupPermission`,
that checks if the user has permission to access a specific endpoint based on their group membership. 

``` javascript
function groupPermission(group_name: string): MiddlewareHandler {
  return async (c, next) => {
    const data = c.get("user")
    console.log(data)
    // not group_Name not in user's groups list
    if (!data.groups.includes(group_name))
      throw new HTTPException(401, {
        message: "permission deny",
      })
    await next()
  }
}

app.use("/auth_group_kv/*", validateTokenByKv())
app.use("/auth_group_kv/*", groupPermission("group1"))
app.all("/auth_group_kv/*", async (c) => {
	return c.json({"user": c.get("user")});
});
```


``` bash
$ curl "localhost:8787/auth_group_kv/init?group=group1"
{"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Imxpbm5pbDEiLCJncm91cHMiOlsiZ3JvdXAxIiwiZ3JvdXAyIl0sImV4cCI6MTcwNjQ0MTM5Nn0.CPYHriaZtISflUiSqNW4ibQRqoPPsaMjF8-CLnAbRV8"}

$ curl localhost:8787/auth_group_kv -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Imxpbm5pbDEiLCJncm91cHMiOlsiZ3JvdXAxIiwiZ3JvdXAyIl0sImV4cCI6MTcwNjQ0MTM5Nn0.CPYHriaZtISflUiSqNW4ibQRqoPPsaMjF8-CLnAbRV8"
{"user":{"username":"linnil1","groups":["group1","group2"],"exp":1706441396}}

$ curl "localhost:8787/auth_group_kv/init?group=group2"
{"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Imxpbm5pbDIiLCJncm91cHMiOlsiZ3JvdXAyIl0sImV4cCI6MTcwNjQ0MTQxOH0.DcVUPk3e1ArKDUkKzu5inyMKYrWu7E05ub9srbdkPPw"}

$ curl localhost:8787/auth_group_kv -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Imxpbm5pbDIiLCJncm91cHMiOlsiZ3JvdXAyIl0sImV4cCI6MTcwNjQ0MTQxOH0.DcVUPk3e1ArKDUkKzu5inyMKYrWu7E05ub9srbdkPPw"
{"error":"permission deny"}
```
