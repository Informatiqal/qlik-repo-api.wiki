# Generic client

When interacting with Repository API sometimes there is a need to access url which is not actually part of the Repository API endpoints. For this reason
`qlik-repo-api` also expose `genericClient` method.

When using `genericClient` the same authentication is used but the url have to be specified by the developer.

`genericClient` exposes `Get`, `Delete`, `Post` and `Put` methods.

An example for `Get` request:

```javascript
const repoApi = new QlikRepoApi.client({
  host: "sense-instance.com",
  port: 4242,
  httpsAgent: httpsAgentCert,
  authentication: {
    user_dir: "SOME_USER_DIR",
    user_name: "SOME_USER_ID",
  },
});

const someResponse = repoApi.genericClient.Get("/qrs/about");
```

In the above example we did not specified any dedicated method and just made an `Get` HTTP request
